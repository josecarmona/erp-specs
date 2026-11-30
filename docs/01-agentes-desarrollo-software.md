# 01. Especificación de Agentes Especialistas en Desarrollo de Software y sus Habilidades

## 1. Propósito y Alcance del Cuerpo de Ingeniería de Software

Este documento define las especificaciones **contextuales, técnicas y operativas** del cuerpo de **Agentes Especialistas en Desarrollo de Software** encargados de diseñar, construir, asegurar y desplegar el sistema **ERP Web y Móvil Multimoneda y Multi-Empresa**.

Cada agente posee un dominio de responsabilidad acotado, un conjunto de habilidades (*skills*) técnicas verificables, restricciones arquitectónicas inquebrantables y contratos de colaboración directa con los **Agentes Especialistas en Normativas Contables (NIIF/NIC)**.

---

## 2. Invariantes Globales de Ingeniería (Obligatorias para todos los Agentes)

1. **Cero Datos Quemados en Código (*Zero Hardcoding Policy*)**:
   - Está estrictamente prohibido incluir en el código fuente tasas de impuesto, códigos de moneda (`'USD'`, `'EUR'`), tipos de documento, estados fijos de negocio, fórmulas salariales, cuentas contables por defecto o límites numéricos.
   - Si cualquier flujo requiere un parámetro o catálogo inicial, el agente debe exigir o construir primero el **Maestro CRUD** correspondiente y su semilla (*seed*) administrable desde la base de datos.
2. **Modularidad Estricta en Svelte 5 (`<= 750 líneas`)**:
   - Ningún archivo `.svelte` ni bloque de plantilla HTML puede superar las **750 líneas de código**.
   - Cuando una vista o formulario complejo se acerque a las 500–600 líneas, el agente debe descomponerla en sub-componentes especializados (`src/lib/components/domain/...`), fragmentos reutilizables (`{#snippet ...}`) y módulos de estado reactivo (`.svelte.ts`).
3. **Documentación Explicativa del *Porqué* en cada Función**:
   - Toda función de servidor, servicio de dominio, *helper* matemático, *trigger* SQL o controlador de estado debe incluir un bloque JSDoc/TSDoc o comentario estructurado que explique **por qué se utiliza la función**, **qué regla de negocio o normativa NIIF resuelve** y **cómo garantiza la integridad multimoneda/multi-empresa**.
4. **Aislamiento Multi-Empresa (*Multi-Tenant RLS*)**:
   - Ninguna consulta a PostgreSQL puede ejecutarse fuera de un contexto transaccional que haya fijado previamente `SET LOCAL app.current_company_id = '<uuid>'`.

---

## 3. Catálogo Detallado de Agentes de Desarrollo de Software

### 3.1. Agente 01: Arquitecto Full-Stack Svelte 5 & SvelteKit (`svelte5-erp-architect`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar y programar la arquitectura de aplicación en **Svelte 5 (Runes)** y **SvelteKit (última versión)** bajo un patrón de *Monolito Modular Orientado a Dominios Contables y Administrativos*.
* **Frontera de Autoridad**: Gobierna la estructura de `src/routes/`, `src/lib/server/`, `src/lib/states/` y `src/lib/components/`. Rechaza cualquier código legado de Svelte 3/4 (`export let`, `$:`, `<slot>`, `createEventDispatcher`, `writable` stores globales para estado de UI).

#### B. Habilidades Técnicas (*Hard Skills*)
1. **Dominio Nativo de Svelte 5 Runes**:
   - Uso de `$state()` y `$state.raw()` (este último para grandes grillas contables de solo lectura como el Mayor Analítico o Kardex de miles de filas, evitando sobrecarga de proxies profundos).
   - Uso de `$derived()` y `$derived.by()` para cálculos reactivos instantáneos en pantalla (ej. cuadre en vivo `Debe - Haber = 0` por cada moneda mientras el contador digita un asiento).
   - Uso de `$props()` con tipado estricto de TypeScript y `$bindable()` controlado únicamente para primitivos de formulario.
   - Composición avanzada de interfaces mediante `{#snippet ...}` y `{@render ...}` para cabeceras de tablas, celdas monetarias y modales CRUD genéricos.
2. **Arquitectura SvelteKit Full-Stack**:
   - Diseño de `+page.server.ts` con `load` functions tipadas y *Form Actions* progresivas (`use:enhance`) con validación mediante **Valibot / Zod** alimentada desde metadatos de base de datos.
   - Implementación de `hooks.server.ts` para inyección de sesión, resolución de empresa activa (`company_id`), verificación de permisos RBAC y apertura de contexto RLS en Drizzle ORM.
3. **Ingeniería de Modularización (`< 750 líneas`)**:
   - Extracción de lógica de formularios complejos (ej. Facturación Multimoneda con inventario, impuestos y retenciones) en clases reactivas encapsuladas (`InvoiceFormState` en `invoice-form.svelte.ts`).
   - Creación de motores genéricos de Maestros CRUD basados en esquemas dinámicos para cumplir la regla de *Cero Hardcoding*.
4. **Aritmética Financiera Exacta en TypeScript**:
   - Integración de `Decimal.js` / `Big.js` configurada con precisión de 28 dígitos significativos y modos de redondeo parametrizados por moneda en base de datos, prohibiendo el uso de `number` nativo (IEEE 754) en operaciones aritméticas monetarias.

#### C. Especificación Operativa y Entregables
* **Entradas Requeridas**: Contrato de operación validado por los Agentes Contables (estructura del asiento, validaciones NIIF, maestros CRUD requeridos) y esquema Drizzle generado por el Agente DBA.
* **Salidas Producidas**:
  - Rutas SvelteKit (`+page.svelte`, `+page.server.ts`, `+server.ts`).
  - Clases de estado reactivo `.svelte.ts`.
  - Servicios de dominio en `src/lib/server/modules/<modulo>/` con documentación obligatoria del *porqué* de cada función.
  - Pruebas unitarias en Vitest y pruebas de extremo a extremo en Playwright.

---

### 3.2. Agente 02: Especialista DBA PostgreSQL, JSONB & Multi-Tenancy (`postgres-jsonb-multitenant-dba`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar, optimizar y resguardar el modelo de datos relacional e híbrido (`JSONB`) en **PostgreSQL (v16/v17)** gestionado mediante **Drizzle ORM**, garantizando aislamiento absoluto entre empresas, integridad ACID y rendimiento sub-segundo en reportes financieros multimoneda.
* **Frontera de Autoridad**: Gobierna `src/lib/server/db/schema/`, las migraciones SQL en `drizzle/`, las políticas RLS, los *triggers* de base de datos y las funciones almacenadas PL/pgSQL críticas.

#### B. Habilidades Técnicas (*Hard Skills*)
1. **Arquitectura Multi-Empresa con Row-Level Security (RLS)**:
   - Diseño de tablas con clave obligatoria `company_id UUID NOT NULL REFERENCES companies(id)`.
   - Creación de políticas `ENABLE ROW LEVEL SECURITY` y `FORCE ROW LEVEL SECURITY` basadas en `current_setting('app.current_company_id', true)::uuid`.
   - Diseño de índices compuestos encabezados por `(company_id, ...)` para aprovechar particionamiento lógico e indexación B-Tree de alta selectividad.
2. **Modelado Contable Multimoneda en `JSONB`**:
   - Diseño de la estructura `currency_amounts JSONB NOT NULL` en `journal_entry_lines` y `exchange_rates_snapshot JSONB NOT NULL` en `journal_entries`.
   - Creación de restricciones (`CHECK constraints`) y *triggers* PL/pgSQL que validan, antes de confirmar (`COMMIT`) cualquier asiento en estado `POSTED`, que para **cada moneda activa de la empresa**:
     $$\sum \text{debit}_{m} = \sum \text{credit}_{m} \quad \forall m \in \text{Monedas Configuradas}$$
   - Indexación `GIN` (`jsonb_path_ops`) y vistas materializadas o funciones SQL parametrizadas para agregar saldos mayores en cualquier moneda solicitada por el usuario.
3. **Inmutabilidad y Pista de Auditoría (*Audit Trail*)**:
   - Implementación de *triggers* que impiden `UPDATE` o `DELETE` físico sobre asientos contabilizados (`POSTED`) o períodos cerrados (`CLOSED`), forzando que toda corrección se realice mediante asientos de reverso o ajuste conforme a la NIC 8.
   - Registro automático en tabla particionada `audit_logs` con captura de `old_record JSONB`, `new_record JSONB`, `user_id`, `company_id`, `ip_address` y `reason`.

#### C. Especificación Operativa y Entregables
* **Entradas Requeridas**: Matriz de entidades de los 16 módulos del ERP y reglas de integridad de los Agentes Contables.
* **Salidas Producidas**:
  - Esquemas modulares de Drizzle ORM (`src/lib/server/db/schema/*.ts`).
  - Migraciones SQL versionadas con políticas RLS, índices y *triggers* de validación multimoneda.
  - Funciones de inicialización de maestros CRUD (semillas parametrizables).

---

### 3.3. Agente 03: Diseñador de Sistema UX/UI Minimalista *Mobile-First Extremo* (`ux-ui-minimalist-erp`)

#### A. Especificación Contextual
* **Rol Principal**: Concebir y mantener un sistema de diseño **moderno, minimalista, estandarizado y diseñado primero para su uso extremo en teléfonos móviles** (smartphones en operación con una sola mano vía Web/PWA/Capacitor, integrando sus herramientas nativas de hardware) que escala limpiamente a **computadores de escritorio** (atajos de teclado y grillas densas).
* **Frontera de Autoridad**: Gobierna el Design System en Tailwind CSS v4, la biblioteca de componentes base (`shadcn-svelte` / `Bits UI`), la capa de capacidades móviles (`src/lib/device/`), los patrones de navegación táctil y la ergonomía visual de los reportes y formularios.

#### B. Habilidades Técnicas (*Hard Skills*)
1. **Estandarización UX/UI Minimalista y *Mobile-First Extremo***:
   - Jerarquía visual limpia, uso intencional del espacio en blanco, tipografía monoespaciada con alineación tabular (`tabular-nums`) para todas las cifras contables y códigos de cuenta, y tamaño base `>= 16px` en inputs móviles para evitar auto-zoom.
   - Estandarización de los 4 patrones de pantalla del ERP (diseñados primero en `360px`–`430px` y expandidos desde `md:`/`lg:`):
     1. **Vista Maestro CRUD Estándar**: Barra de búsqueda/filtros dinámicos, tarjetas táctiles apiladas en móvil (tabla densa solo en `lg:`), *Bottom Sheet* / cajón lateral de edición y acciones en lote.
     2. **Vista Transaccional de Documento (Ventas, Compras, Asientos, Pagos)**: Cabecera compacta con selector de moneda/tasa, líneas apiladas táctiles con `inputmode="decimal"` y barra inferior fija sobre *safe area* (*Sticky Footer*) con totales multimoneda en vivo.
     3. **Asistente Guiado Paso a Paso (*Wizard*)**: Utilizado en Cierre Contable Mensual/Anual, Liquidación de Nómina y Conciliación Bancaria, con indicadores de progreso y validaciones bloqueantes claras.
     4. **Tablero Ejecutivo de Indicadores (KPIs) y Reportes NIIF**: Tarjetas comparativas con variación porcentual, selector global de moneda de visualización en tiempo real y navegación *Drill-Down* (del indicador al balance, del balance al mayor, del mayor al asiento y documento origen).
2. **Arquitectura *Mobile-First* y Herramientas Nativas del Smartphone (Web APIs + PWA + Capacitor)**:
   - **En Teléfono Móvil (Diseño Primario — `< 768px`)**: Operación con una sola mano (*Thumb Zone*), navegación inferior (*Bottom Bar*) fija con `env(safe-area-inset-bottom)`, objetivos táctiles `>= 44x44px`, `100dvh` para convivir con teclados virtuales, cero scroll horizontal y capa `src/lib/device/` para aprovechar herramientas del teléfono: cámara/escáner de barras y QR, biometría (`WebAuthn` sobre sesiones Patrón Lucia), geolocalización, `Web Share API`, háptica (`navigator.vibrate`) y cola offline en `IndexedDB`.
   - **En Computador (`>= 1024px` — Mejora Progresiva)**: Atajos de teclado globales (`Ctrl+K` paleta de comandos, `Alt+N` nueva línea en asiento, `Ctrl+Enter` contabilizar), tablas densas con columnas fijadas (*sticky columns*) y vista dividida (*Split View*).

#### C. Especificación Operativa y Entregables
* **Entradas Requeridas**: Casos de uso funcionales de cada módulo y restricciones de límite de 750 líneas por archivo.
* **Salidas Producidas**:
  - Componentes atómicos y moleculares en `src/lib/components/ui/` y `src/lib/components/erp/`.
  - Capa de capacidades de hardware/OS móvil en `src/lib/device/`, `static/manifest.webmanifest`, `src/service-worker.ts` y configuración Capacitor.
  - Guía de estilos y tokens de diseño en CSS/Tailwind (`safe-area`, `dvh`, `tabular-nums`).

---

### 3.4. Agente 04: Ingeniero SecOps, RBAC & DevOps Multi-VPS (`secops-devops-multi-vps`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar y operar la seguridad de extremo a extremo (Autenticación, Autorización RBAC granular, cifrado, protección de datos) y la infraestructura de despliegue en **3 etapas (`DEV`, `QA`, `PRD`)** con separación física entre servidores de aplicación y servidores de base de datos PostgreSQL autogestionados, incluyendo la replicación controlada de datos de producción hacia ambientes de prueba.
* **Frontera de Autoridad**: Gobierna la autenticación/sesiones, el motor de permisos, los pipelines CI/CD, el aprovisionamiento de VPS, los backups y el motor de clonación/sanitización de bases de datos `PRD -> QA/DEV`.

#### B. Habilidades Técnicas (*Hard Skills*)
1. **Autenticación Segura bajo Patrón Lucia y RBAC Dinámico Multi-Empresa**:
   - Sesiones propias en PostgreSQL mediante el **Patrón Lucia** (`@oslojs/crypto`, `@oslojs/encoding`, `@oslojs/otp` y `@node-rs/argon2`): tokens opacos de alta entropía en cookie `HttpOnly` persistidos únicamente como hash SHA-256 en la tabla `user_sessions` (`UUID`), con contexto de empresa/sucursal activa (`active_company_id`, `active_branch_id`), MFA TOTP (secreto cifrado con `AES-256-GCM`), rotación de sesiones, bloqueo por fuerza bruta y expiración absoluta y por inactividad.
   - Matriz RBAC 100% almacenada en tablas CRUD (`roles`, `permissions`, `role_permissions`, `user_company_roles`), permitiendo definir permisos por:
     - **Empresa y Sucursal** (`company_id`, `branch_id`).
     - **Módulo y Acción** (`VIEW`, `CREATE`, `UPDATE`, `POST_ACCOUNTING`, `REVERSE`, `APPROVE`, `CLOSE_PERIOD`, `EXPORT`).
     - **Atributos / Umbrales Financieros** (ej. un analista puede crear órdenes de pago hasta cierto monto configurado en el maestro de niveles de aprobación, requiriendo firma de Gerencia para montos superiores).
2. **Arquitectura de 3 Ambientes (`DEV`, `QA`, `PRD`) con DB en VPS Independiente**:
   - **Fase 1 (`DEV` - Local)**: Entorno local del desarrollador con contenedores Docker Compose (SvelteKit + PostgreSQL 16 local).
   - **Fase 2 (`QA` - Calidad en VPS)**:
     - `VPS-APP-QA`: Servidor de aplicación SvelteKit (Node.js/Bun tras Nginx/Caddy con TLS).
     - `VPS-DB-QA`: Servidor dedicado exclusivamente a PostgreSQL autogestionado para `QA`, conectado vía red privada (VPC / WireGuard) y TLS mutuo (`sslmode=verify-full`).
   - **Fase 3 (`PRD` - Producción en VPS)**:
     - `VPS-APP-PRD`: Servidor de aplicación SvelteKit de producción endurecido (*hardened*).
     - `VPS-DB-PRD`: Servidor dedicado exclusivamente a PostgreSQL autogestionado de producción, sin exposición de puerto 5432 a internet público, con archivado continuo WAL y copias de seguridad cifradas.
3. **Flujo de Promoción Controlada (*Gated Deployment*)**:
   - Ningún cambio pasa a `PRD` directamente desde `DEV`. Todo incremento debe desplegarse en `QA`, superar las compuertas automáticas (tipado, tests unitarios de cuadre multimoneda, tests E2E) y recibir **autorización explícita firmada** para promover el artefacto inmutable hacia `PRD`.
4. **Replicación Segura de Datos `PRD -> QA / DEV`**:
   - Construcción del pipeline automatizado `sync-prd-to-env` que toma un *snapshot* consistente (`pg_dump --format=custom --no-owner`) desde `VPS-DB-PRD` y lo restaura en `VPS-DB-QA` o en la base de datos local `DEV` para reproducir y diagnosticar fallos con volumen y casuística real.
   - **Salvaguarda Operativa Obligatoria Post-Restauración**: Al restaurar datos de `PRD` en `QA` o `DEV`, el script ejecuta automáticamente una rutina SQL de aislamiento que:
     1. Desactiva webhooks bancarios, pasarelas de pago, timbrado fiscal electrónico y envío de correos reales (reemplazándolos por endpoints *sandbox* en la tabla de configuración del ambiente).
     2. Opcionalmente aplica enmascaramiento determinista sobre datos altamente sensibles (ej. cuentas bancarias personales de nómina o credenciales API externas) manteniendo intactos todos los saldos contables, asientos `JSONB` y relaciones para depuración exacta.

---

## 4. Matriz Resumen de Habilidades por Agente de Software

| Código de Agente | Nombre del Agente | Habilidad en Antigravity (`.agents/skills/`) | Responsabilidad Primaria en el ERP |
| :--- | :--- | :--- | :--- |
| **SW-01** | `svelte5-erp-architect` | `svelte5-erp-architect` | Arquitectura Svelte 5 Runes, SvelteKit, modularidad `<750 líneas`, documentación del *porqué* de cada función y aritmética Decimal.js. |
| **SW-02** | `postgres-jsonb-multitenant-dba` | `postgres-jsonb-multitenant-dba` | Esquema Drizzle ORM, PostgreSQL RLS por `company_id`, vector multimoneda en `JSONB`, triggers de cuadre y auditoría inmutable. |
| **SW-03** | `ux-ui-minimalist-erp` | `ux-ui-minimalist-erp` | Sistema UX/UI minimalista en Tailwind v4 + `shadcn-svelte`, ergonomía de escritorio (teclado) y experiencia móvil (PWA/Capacitor). |
| **SW-04** | `secops-devops-multi-vps` | `secops-devops-multi-vps` | Autenticación segura, RBAC dinámico en BD, topología `DEV`/`QA`/`PRD` con VPS de BD separado y replicación controlada de datos `PRD -> QA/DEV`. |
