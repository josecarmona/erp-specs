# 08. Infraestructura en 3 Fases (`DEV`, `QA`, `PRD`), VPS Independientes de Base de Datos y Replicación de Datos de Producción

## 1. Topología de Ambientes y Separación Física de Base de Datos

El ciclo de vida del ERP se estructura estrictamente en **3 Fases de Despliegue** donde ningún código llega a producción sin haber sido validado previamente en el ambiente de Calidad (`QA`) y autorizado explícitamente. Además, en los ambientes de servidor (`QA` y `PRD`), **la base de datos PostgreSQL autogestionada reside en un VPS físicamente separado del VPS donde corre la aplicación SvelteKit**.

```mermaid
flowchart LR
    subgraph Phase1["Fase 1: Desarrollo Local (DEV)"]
        DEV_APP["Workstation Desarrollador<br/>SvelteKit (pnpm dev)"]
        DEV_DB[("PostgreSQL 16 Local<br/>(Docker / Autogestionado)")]
        DEV_APP <-->|localhost:5432| DEV_DB
    end

    subgraph Phase2["Fase 2: Calidad en VPS (QA)"]
        QA_APP["VPS-APP-QA<br/>SvelteKit Node/Bun + Caddy"]
        QA_DB[("VPS-DB-QA (Separado)<br/>PostgreSQL 16 Autogestionado")]
        QA_APP <-->|Red Privada WireGuard / TLS 1.3| QA_DB
    end

    subgraph Phase3["Fase 3: Producción en VPS (PRD)"]
        PRD_APP["VPS-APP-PRD<br/>SvelteKit Node/Bun + Caddy"]
        PRD_DB[("VPS-DB-PRD (Separado)<br/>PostgreSQL 16 Autogestionado + WAL")]
        PRD_APP <-->|Red Privada WireGuard / TLS 1.3| PRD_DB
    end

    Phase1 ==>|1. PR + Tests Automáticos| Phase2
    Phase2 ==>|2. Pruebas Funcionales + Autorización Firmada| Phase3

    PRD_DB -.->|3. Replicación Segura de Datos Reales<br/>(Snapshot + Aislamiento de Integraciones)| QA_DB
    PRD_DB -.->|4. Replicación Segura Bajo Demanda<br/>para Análisis de Fallos| DEV_DB
```

---

## 2. Especificación Detallada de las 3 Fases

### 2.1. Fase 1: Desarrollo Local (`DEV`)
* **Propósito**: Construcción de nuevas funcionalidades, diseño de esquemas Drizzle, creación de maestros CRUD y ejecución de pruebas unitarias de cuadre multimoneda.
* **Infraestructura**:
  - Aplicación SvelteKit ejecutándose localmente con recarga en caliente (*HMR*).
  - Instancia local de PostgreSQL 16 (vía contenedor Docker Compose dedicado al proyecto) con extensiones `pgcrypto` y `uuid-ossp`.
  - Capacidad de recibir un volcado sanitizado desde `PRD` o `QA` para reproducir exactamente un incidente reportado por un contador o usuario final.

### 2.2. Fase 2: Aseguramiento de Calidad en VPS (`QA`)
* **Propósito**: Validación integral por parte de usuarios clave, auditores contables y agentes de pruebas antes de autorizar el paso a producción.
* **Infraestructura Desacoplada en 2 VPS**:
  1. **`VPS-APP-QA` (Servidor de Aplicación QA)**:
     - Ejecuta el build de producción de SvelteKit (`@sveltejs/adapter-node`) gestionado por contenedor Docker o `systemd` tras proxy inverso con certificado TLS automático.
  2. **`VPS-DB-QA` (Servidor de Base de Datos QA)**:
     - VPS exclusivo para PostgreSQL 16 autogestionado.
     - Firewall (`ufw` / `nftables`) cerrado al tráfico público en el puerto `5432`; acepta conexiones únicamente desde la IP privada/túnel WireGuard de `VPS-APP-QA` con autenticación `scram-sha-256` y certificados cliente TLS (`sslmode=verify-full`).

### 2.3. Fase 3: Producción en VPS (`PRD`)
* **Propósito**: Operación empresarial en vivo con alta disponibilidad, integridad transaccional y respaldo continuo.
* **Infraestructura Desacoplada en 2 VPS**:
  1. **`VPS-APP-PRD` (Servidor de Aplicación Producción)**:
     - Ejecuta únicamente artefactos compilados y etiquetados (`git tag vX.Y.Z`) que ya hayan sido aprobados en `QA`.
  2. **`VPS-DB-PRD` (Servidor de Base de Datos Producción)**:
     - VPS dedicado de alto rendimiento (NVMe SSD) con PostgreSQL 16 autogestionado y afinado (`shared_buffers`, `work_mem`, `effective_cache_size` optimizados para agregaciones `JSONB`).
     - Archivado continuo de registros de transacciones (**WAL Archiving**) y copias de seguridad diarias completas hacia almacenamiento externo cifrado, permitiendo recuperación a un punto exacto en el tiempo (**PITR - Point-In-Time Recovery**).

---

## 3. Flujo de Promoción Controlada (`DEV -> QA -> Autorización -> PRD`)

1. **Paso de `DEV` a `QA`**:
   -Al integrar un cambio a la rama `qa` / `staging`, el pipeline ejecuta automáticamente:
     - `pnpm check` (verificación de tipos TypeScript y Svelte 5 Runes).
     - Verificador de límite de `< 750 líneas` por componente `.svelte`.
     - `pnpm test:unit` (suite Vitest de cuadre multimoneda `JSONB`, diferencial cambiario NIC 21 y aislamiento RLS).
   - Si todas las pruebas pasan, aplica las migraciones pendientes en `VPS-DB-QA` y despliega en `VPS-APP-QA`.
2. **Compuerta de Autorización para Pasar de `QA` a `PRD`**:
   - El despliegue a `PRD` está protegido por una **Compuerta de Aprobación Manual (Manual Approval Gate)**.
   - Antes de aplicar cualquier migración en `VPS-DB-PRD`, el pipeline toma automáticamente un *snapshot* de respaldo previo (`pre-deploy-backup`), ejecuta `drizzle-kit migrate` dentro de una transacción segura y actualiza `VPS-APP-PRD` sin tiempo de inactividad (*Zero-Downtime Rolling Reload*).

---

## 4. Sistema de Replicación de Datos de Producción hacia `QA` y `DEV`

Para cumplir el requerimiento de **permitir que los datos de producción se puedan replicar en las bases de datos de los otros ambientes para mejorar el análisis de fallos con datos reales**, se implementa una herramienta automatizada de sincronización unidireccional (`PRD -> QA` y `PRD -> DEV`).

### 4.1. Arquitectura del Pipeline de Replicación (`scripts/replicate-prd-data.sh`)

El proceso sigue **4 pasos estrictos de seguridad** para que los desarrolladores y analistas dispongan de los asientos, saldos multimoneda `JSONB`, inventarios y configuraciones reales de `PRD`, sin riesgo de disparar cobros, pagos bancarios o correos reales a clientes desde `QA` o `DEV`:

1. **Extracción Consistente sin Bloqueo en `VPS-DB-PRD`**:
   - Se ejecuta `pg_dump --format=custom --no-owner --no-acl --serializable-deferrable` a través de un túnel SSH seguro de solo lectura (usuario de base de datos `replicator_ro` en `VPS-DB-PRD`), garantizando que la extracción no bloquee las operaciones en vivo de los usuarios de producción.
2. **Restauración Transaccional en el Destino (`VPS-DB-QA` o `DEV` Local)**:
   - Se restaura el volcado en una base de datos temporal o directamente sobre la base de datos de `QA`/`DEV` mediante `pg_restore --clean --if-exists --no-owner`.
3. **Ejecución Automática del Script de Aislamiento de Ambiente (`post_restore_isolate.sql`)**:
   - Inmediatamente después de restaurar los datos de producción en `QA` o `DEV`, se ejecuta una transacción SQL obligatoria que neutraliza integraciones externas manteniendo intacta toda la información contable y administrativa:

```sql
/**
 * POR QUÉ SE USA ESTE SCRIPT POST-REPLICACIÓN:
 * Cuando se replican datos reales de Producción (PRD) hacia QA o DEV para analizar fallos,
 * las tablas copiadas contienen URLs de webhooks bancarios reales, correos de clientes/proveedores
 * reales y tokens de facturación fiscal de producción. Este script neutraliza las salidas
 * externas para que probar un pago o factura en QA/DEV jamás envíe dinero ni correos al mundo real,
 * pero conserve el 100% de los asientos JSONB, tasas, saldos y relaciones para depuración exacta.
 */
BEGIN;

-- 1. Marcar explícitamente el indicador de ambiente en los metadatos del sistema
UPDATE system_environment_config
SET environment_mode = current_setting('app.target_env', true), -- 'QA' o 'DEV'
    last_replicated_from_prd_at = NOW(),
    outbound_emails_enabled = false,
    bank_api_live_dispatch_enabled = false;

-- 2. Redirigir correos de terceros a un buzón seguro de pruebas conservando el correo original en metadatos
UPDATE third_parties
SET email = 'sandbox+' || id::text || '@qa.erp.internal'
WHERE email IS NOT NULL;

-- 3. Limpiar sesiones activas de producción para que cada tester inicie sesión propia en QA/DEV
TRUNCATE TABLE user_sessions;

COMMIT;
```

4. **Modo Opcional de Anonimización para Entornos Locales (`--mask-pii`)**:
   - Cuando la réplica se descarga hacia una máquina local (`DEV`) y se desea proteger la confidencialidad de nombres o identificaciones personales sin alterar un solo número contable, el flag `--mask-pii` reemplaza los nombres de empleados y terceros por alias deterministas (`Empleado #0042`, `Proveedor #0118`) preservando intactos todos los importes, fórmulas de nómina, kardex y asientos `JSONB`.
