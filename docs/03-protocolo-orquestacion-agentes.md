# 03. Protocolo de Orquestación y Trabajo Conjunto entre Agentes de Software y Agentes Contables

## 1. Filosofía de Co-Diseño: El Contrato Binario Administrativo-Contable

En la construcción de un ERP de clase empresarial, el mayor riesgo de fracaso ocurre cuando los desarrolladores programan pantallas operativas sin comprender el impacto en los Estados Financieros NIIF, o cuando los contadores definen reglas teóricas que no escalan en bases de datos multimoneda de alta concurrencia.

Para eliminar esa brecha, este protocolo establece que **ningún módulo o historia de usuario del ERP puede diseñarse, codificarse ni promoverse a `QA`/`PRD` sin la firma conjunta de al menos un Agente de Desarrollo de Software y un Agente de Normativas Contables**.

---

## 2. Flujo de Trabajo Colaborativo en 6 Etapas

```mermaid
sequenceDiagram
    autonumber
    participant User as Usuario / Product Owner
    participant Acc as Agentes Contables (AC-01..05)
    participant DBA as Agente DBA (SW-02)
    participant Arch as Agente Svelte 5 (SW-01)
    participant UI as Agente UX/UI (SW-03)
    participant Sec as Agente SecOps/DevOps (SW-04)

    User->>Acc: Solicita desarrollar o modificar una Operación del ERP (Macro-Tareas 1..16)
    Acc->>Acc: 1. Define Regla NIIF/NIC, Maestros CRUD previos y Plantilla de Asiento Multimoneda JSONB
    Acc->>DBA: 2. Entrega Contrato Contable-Administrativo
    DBA->>DBA: 3. Modela Tablas Drizzle, Políticas RLS (company_id) y Triggers de Cuadre JSONB
    DBA->>Arch: 4. Expone Esquema Tipado y Transacciones Seguras
    Arch->>UI: 5. Co-diseña Componentes Svelte 5 (<750 líneas) Desktop/Móvil y estados Runes
    Arch->>Sec: 6. Registra Permisos RBAC en BD y ejecuta suite en DEV -> Promoción a QA -> Aprobación -> PRD
```

---

## 3. Estructura Estándar de la "Ficha de Especificación de Operación"

Cada vez que los agentes trabajen juntos sobre cualquiera de las 16 macro-tareas del ERP, deben producir y validar una ficha técnica y contable con los siguientes **8 bloques obligatorios**:

1. **Identificación y Alcance**:
   - Código de operación, Macro-Tarea asociada (1 a 16), Agente Contable responsable y Agente de Software responsable.
2. **Maestros CRUD Requeridos (Validación de Cero Hardcoding)**:
   - Lista explícita de tablas de configuración de las que se alimenta la operación. Si falta algún atributo configurable, se especifica primero su pantalla CRUD.
3. **Normativa NIIF / NIC Aplicable**:
   - Cita exacta de la norma internacional (ej. NIC 2 párrafo 9 para valoración al menor entre costo y VNR; NIC 21 párrafos 21-28 para reconocimiento inicial y diferencias de cambio) y cómo el algoritmo la implementa.
4. **Flujo Operativo y Estados del Documento**:
   - Transiciones de estado gobernadas por tabla maestra (ej. `BORRADOR` -> `APROBADO` -> `CONTABILIZADO` -> `ANULADO_CON_REVERSO`).
5. **Plantilla del Asiento Contable Multimoneda (`JSONB`)**:
   - Esquema exacto de líneas de Débito y Crédito, indicando de qué regla parametrizada se obtiene cada `account_id`, cómo se calcula el vector `currency_amounts` para cada moneda configurada de la empresa y cómo se maneja el diferencial cambiario si aplica.
6. **Interrelación con Otros Módulos del ERP**:
   - Qué eventos dispara hacia aguas abajo (ej. una Factura de Compra de un bien inventariable actualiza el Kardex en Inventarios, genera la Cuenta por Pagar para Pagos a Proveedores, registra el crédito fiscal e impacta el Flujo de Caja proyectado en Tesorería).
7. **Arquitectura de Componentes Svelte 5 (Control de `< 750 líneas`)**:
   - Desglose de los archivos `.svelte` y `.svelte.ts` que implementarán la interfaz en escritorio y móvil, garantizando que ningún archivo supere las 750 líneas y que toda función documente **por qué** existe.
8. **Controles de Seguridad RBAC y Auditoría**:
   - Permisos requeridos para ejecutar la operación, políticas RLS involucradas y eventos capturados en la bitácora de auditoría contable.

---

## 4. Compuertas de Calidad (*Quality Gates*) entre Agentes

Antes de que una funcionalidad pase del entorno local (`DEV`) al VPS de Calidad (`QA`) y posteriormente al VPS de Producción (`PRD`), debe superar **5 Compuertas de Calidad Obligatorias**:

### Compuerta QG-1: Cumplimiento Cero-Hardcoding (`AC-01` + `SW-01`)
* **Criterio**: Inspección estática del código para verificar la ausencia de cadenas mágicas de monedas, tasas impositivas fijas, códigos de cuentas contables cableados o fórmulas de nómina estáticas.
* **Acción Correctiva**: Si se detecta un valor fijo en código, el despliegue se bloquea y se ordena la creación del Maestro CRUD correspondiente.

### Compuerta QG-2: Cuadre Multimoneda y Relación Contable (`AC-02` + `SW-02`)
* **Criterio**: Ejecución de pruebas automatizadas en Vitest contra PostgreSQL real validando que:
  1. En cada asiento generado, `SUM(debit) == SUM(credit)` para todas las monedas configuradas en la empresa dentro de `currency_amounts` (`JSONB`).
  2. Al consultar el Balance de Comprobación, Estado de Resultados y Balance General en Moneda 1 (`USD`), Moneda 2 (`EUR`) y Moneda 3 (`VES`/`COP`/`MXN`), la ecuación patrimonial cuadra exactamente al centavo en cada una de ellas.

### Compuerta QG-3: Modularidad Svelte 5 y Documentación del *Porqué* (`SW-01` + `SW-03`)
* **Criterio**:
  1. Verificación automática de conteo de líneas: ningún archivo `.svelte` supera las **750 líneas**.
  2. Uso exclusivo de Svelte 5 Runes (`$state`, `$derived`, `$props`) y `{#snippet}` / `{@render}`.
  3. Toda función exportada o de lógica de negocio cuenta con su bloque documental explicando **por qué se usa** y su propósito contable/técnico.
  4. Validación prioritaria *Mobile-First Extremo* en viewports móviles (`360x800` / `375x812`: cero overflow horizontal `scrollWidth <= innerWidth`, objetivos táctiles `>= 44x44px` y usabilidad con teclado virtual) seguida de validación en escritorio (`1440px`).

### Compuerta QG-4: Aislamiento Multi-Empresa (RLS) y RBAC (`SW-02` + `SW-04`)
* **Criterio**: Prueba automatizada de intrusión cruzada (*Cross-Tenant Isolation Test*) donde una sesión autenticada en la `Empresa A` intenta leer, modificar o contabilizar registros con UUIDs pertenecientes a la `Empresa B`, verificando que PostgreSQL RLS devuelva cero filas o rechace la escritura a nivel de motor de base de datos.

### Compuerta QG-5: Validación en `QA` con Datos Replicados de `PRD` (`SW-04` + `AC-05`)
* **Criterio**: Despliegue en `VPS-APP-QA` conectado a `VPS-DB-QA` (alimentado con una réplica actualizada y aislada de `VPS-DB-PRD`), ejecución de migraciones Drizzle sin pérdida de datos y autorización formal antes de promover a `PRD`.
