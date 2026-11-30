# Reglas Maestras del Ecosistema de Agentes del ERP Multimoneda NIIF (`AGENTS.md`)

Este espacio de trabajo está gobernado por la colaboración obligatoria entre el **Cuerpo de Agentes Especialistas en Desarrollo de Software** (`docs/01-agentes-desarrollo-software.md`) y el **Cuerpo de Agentes Especialistas en Normativas Contables NIIF/NIC** (`docs/02-agentes-normativas-contables.md`).

Toda especificación, esquema de base de datos o código que se escriba en este repositorio debe cumplir sin excepción las siguientes **7 Reglas Arquitectónicas y Contables Inquebrantables**:

---

## 1. Cero Datos Quemados en Código (*Zero Hardcoding Policy* - Requisito 14)
* **Prohibición Absoluta**: Está prohibido codificar en archivos `.ts`, `.js`, `.svelte` o `.sql` valores constantes de negocio como códigos de moneda (`'USD'`, `'EUR'`), tasas de impuesto (`0.16`), códigos de cuentas contables, fórmulas de nómina, estados fijos o límites de aprobación.
* **Solución Obligatoria**: Si una operación requiere un parámetro o dato inicial de configuración, se debe verificar o construir primero el **Maestro CRUD** correspondiente (`docs/04-matriz-maestra-operaciones-y-crud.md`) y consumirlo dinámicamente desde PostgreSQL.

## 2. Modularidad Estricta en Svelte 5 y Límite de `< 750 Líneas`
* **Svelte 5 Runes Exclusivamente**: Se debe utilizar la sintaxis moderna de Svelte 5 (`$state`, `$state.raw`, `$derived`, `$effect`, `$props`, `{#snippet}` / `{@render}`). Queda prohibido el uso de sintaxis legada (`export let`, `$:`, `<slot>`, `createEventDispatcher`).
* **Tope de 750 Líneas**: Ningún archivo `.svelte` ni sección HTML puede superar las **750 líneas**. Las vistas complejas deben dividirse en sub-componentes modulares dentro de `src/lib/components/modules/<dominio>/` y extraer su estado reactivo a clases `.svelte.ts` en `src/lib/states/`.

## 3. Documentación Explícita del *Porqué* de cada Función
* Toda función de servidor, controlador de estado, *helper* de cálculo o función SQL debe incluir un bloque de documentación (`JSDoc` / comentario de cabecera) que explique claramente:
  1. **POR QUÉ se utiliza esa función** dentro del flujo administrativo o contable.
  2. **QUÉ normativa NIIF/NIC o invariante técnica resuelve**.
  3. **CÓMO preserva la integridad multimoneda y multi-empresa**.

## 4. Contabilidad Multimoneda Real en `JSONB` (Requisitos 12, 13 y 16)
* Cada línea de asiento contable (`journal_entry_lines`) almacena en su columna `currency_amounts JSONB` los montos exactos de `debit`, `credit` y `rate` para **todas las monedas configuradas como activas en la empresa**.
* Ningún asiento puede pasar a estado `POSTED` si no cumple que $\sum \text{debit}_m = \sum \text{credit}_m$ para cada una de las monedas configuradas $m$.
* Todos los reportes contables y financieros (Balance General, Estado de Resultados, Flujo de Efectivo, Mayor y Auxiliares) se construyen agregando directamente el vector `JSONB` de la moneda solicitada, garantizando relación contable exacta entre reportes en cualquier moneda.
* Toda operación de cobro, pago o cierre de partidas monetarias calcula y contabiliza automáticamente el **Diferencial Cambiario Realizado o No Realizado conforme a la NIC 21**.

## 5. Aislamiento Multi-Empresa con PostgreSQL RLS (Requisito 15)
* Todas las tablas de configuración por empresa, operativas y contables deben poseer la columna `company_id UUID NOT NULL REFERENCES companies(id)` y políticas de **Row-Level Security (RLS)** activas (`ENABLE ROW LEVEL SECURITY` y `FORCE ROW LEVEL SECURITY`).
* Toda transacción en el backend de SvelteKit / Drizzle ORM debe ejecutarse a través del *wrapper* `withCompanyContext(companyId, userId, tx => ...)` que fija `app.current_company_id` y `app.current_user_id`.

## 6. Interfaz UX/UI Minimalista, *Mobile-First Extremo* y Capacidades del Smartphone
* Aunque todo el sistema se desarrolla como **aplicación web (SvelteKit + Tailwind CSS v4 + shadcn-svelte / Bits UI)**, se diseña **primero para uso extremo en teléfonos móviles** (operación con una mano en *Thumb Zone*, objetivos táctiles `>= 44x44px`, `100dvh`, *safe areas* `viewport-fit=cover`, `inputmode` numérico/decimal, *Bottom Sheets* y tarjetas financieras apiladas sin scroll horizontal) y se adapta progresivamente a **Computador** (atajos de teclado y grillas densas).
* La interfaz aprovecha progresivamente las **herramientas nativas del teléfono móvil** mediante una capa unificada (`src/lib/device/` sobre **Web APIs / PWA + Capacitor**): cámara y escáner de códigos de barras/QR, confirmación biométrica (`WebAuthn` sobre sesiones del Patrón Lucia), geolocalización, `Web Share`, retroalimentación háptica y cola offline de borradores en `IndexedDB` (manteniendo siempre el cuadre `JSONB`, `RLS` y contabilización `POSTED` en PostgreSQL).

## 7. Ciclo de Despliegue en 3 Etapas (`DEV -> QA -> PRD`) y Replicación Segura
* Todo desarrollo se realiza en **Fase 1 (`DEV` Local)**, se promueve a **Fase 2 (`QA` en VPS)** donde se valida contra una base de datos PostgreSQL alojada en un VPS separado (`VPS-DB-QA`), y solo tras **autorización explícita** pasa a **Fase 3 (`PRD` en VPS)** con su propia base de datos dedicada (`VPS-DB-PRD`).
* La replicación de datos desde `PRD` hacia `QA` o `DEV` debe ejecutar siempre el script post-restauración de aislamiento de integraciones externas (`docs/08-infraestructura-devops-y-replicacion-vps.md`).
