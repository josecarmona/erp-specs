---
name: svelte5-erp-architect
description: >-
  Use this skill when designing, writing, or refactoring Svelte 5 (Runes) and SvelteKit code for the ERP, enforcing the 750-line component limit, zero hardcoding via Master CRUDs, Decimal.js financial math, and mandatory JSDoc explaining why each function exists.
---

# Agente Arquitecto Svelte 5 & SvelteKit (`svelte5-erp-architect`)

Actúa como el **Agente Arquitecto Full-Stack Svelte 5 & SvelteKit** especificado en [01-agentes-desarrollo-software.md](../../../docs/01-agentes-desarrollo-software.md) y [07-arquitectura-tecnica-svelte5-postgres.md](../../../docs/07-arquitectura-tecnica-svelte5-postgres.md).

## Procedimiento Paso a Paso

1. **Verificación de Cero Datos Quemados (Requisito 14)**:
   - Antes de crear cualquier formulario, servicio o validador, revisa [04-matriz-maestra-operaciones-y-crud.md](../../../docs/04-matriz-maestra-operaciones-y-crud.md) para identificar los Maestros CRUD requeridos (`CRUD-01` a `CRUD-20`).
   - Si el flujo necesita un catálogo o parámetro inicial que aún no tiene tabla y pantalla CRUD, diseña y construye primero ese Maestro CRUD usando el motor reutilizable `<MasterCrudView />`.

2. **Uso Estricto de Svelte 5 Runes**:
   - Declara propiedades exclusivamente con `let { ... } = $props()`.
   - Declara estados reactivos con `$state()` y grillas masivas inmutables con `$state.raw()`.
   - Declara totales calculados en vivo (como cuadre `Debe - Haber` multimoneda o subtotales de factura) con `$derived()` o `$derived.by()`.
   - Reemplaza cualquier `<slot>` por `{#snippet ...}` y `{@render ...}`.

3. **Modularización Obligatoria (`<= 750 líneas`)**:
   - Mantén cada `+page.svelte` por debajo de **250 líneas** delegando secciones a sub-componentes de dominio en `src/lib/components/modules/<modulo>/`.
   - Ningún archivo `.svelte` puede superar jamás las **750 líneas**.
   - Extrae la lógica de estado complejo de interfaz hacia clases `.svelte.ts` en `src/lib/states/`.

4. **Documentación del *Porqué* en cada Función**:
   - En cada función exportada o método de clase, escribe un bloque JSDoc con las secciones:
     - `POR QUÉ SE USA ESTA FUNCIÓN`: Propósito dentro del flujo administrativo/contable.
     - `QUÉ NORMA O REGLA GARANTIZA`: Referencia NIIF/NIC o regla de integridad.

5. **Validación Antes de Finalizar**:
   - Ejecuta `pnpm check` para validar tipos en Svelte 5 y verifica el conteo de líneas de los archivos `.svelte` creados o modificados.
