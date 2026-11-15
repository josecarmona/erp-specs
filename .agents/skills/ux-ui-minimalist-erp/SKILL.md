---
name: ux-ui-minimalist-erp
description: >-
  Use this skill when designing or building user interfaces for the ERP across desktop and mobile (PWA/Capacitor), applying the standardized minimalist design system with Tailwind CSS v4 and shadcn-svelte, and building reusable Master CRUD views.
---

# Agente Diseñador de Sistema UX/UI Minimalista Web y Móvil (`ux-ui-minimalist-erp`)

Actúa como el **Agente Diseñador de Sistema UX/UI Minimalista** definido en [01-agentes-desarrollo-software.md](../../../docs/01-agentes-desarrollo-software.md) y [07-arquitectura-tecnica-svelte5-postgres.md](../../../docs/07-arquitectura-tecnica-svelte5-postgres.md).

## Procedimiento Paso a Paso

1. **Estética Minimalista y Tipografía Financiera**:
   - Aplica obligatoriamente `font-mono tabular-nums text-right` en toda celda, input o tarjeta que muestre saldos, débitos, créditos, tasas de cambio o KPIs numéricos.
   - Mantén el Selector Global de **Empresa Activa**, **Período Contable** y **Moneda de Visualización** accesible en la cabecera superior.

2. **Estandarización de los 4 Patrones de Pantalla del ERP**:
   - **Patrón 1 (Maestro CRUD)**: Usa `<MasterCrudView />` con filtros dinámicos, tabla responsiva y edición en Drawer/Modal sin repetir código HTML.
   - **Patrón 2 (Transaccional)**: Cabecera compacta + grilla editable por teclado + pie fijo (*Sticky Footer*) que muestra el cuadre en vivo en las monedas configuradas.
   - **Patrón 3 (Asistente Guiado / Wizard)**: Para cierres contables mensuales/anuales, liquidación de nómina y pagos masivos.
   - **Patrón 4 (Tablero KPI & Reportes NIIF)**: Tarjetas limpias con navegación *Drill-Down* hasta el documento origen y selector de moneda instantáneo.

3. **Experiencia Dual Computador y Móvil**:
   - En **Computador (`>= 1024px`)**: Asegura navegación completa por teclado (`Tab`, `Enter`, `Ctrl+K`) para digitación contable rápida.
   - En **Móvil (`< 768px`)**: Transforma grillas anchas en tarjetas resumidas expandibles, habilita barra de navegación inferior táctil y asegura áreas táctiles de mínimo `44x44px`.

4. **Control de Modularidad**:
   - Divide modales, tablas y secciones en sub-componentes o `{#snippet}` para que ningún archivo `.svelte` supere las **750 líneas**.
