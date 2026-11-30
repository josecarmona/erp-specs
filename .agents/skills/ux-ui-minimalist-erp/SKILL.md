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

3. **Diseño *Mobile-First Extremo* y Herramientas del Smartphone**:
   - **En Teléfono Móvil (Prioridad Primaria — `< 768px`)**: Diseña primero para operación con una mano (*Thumb Zone*): tarjetas apiladas expandibles sin scroll horizontal, *Bottom Sheets* en lugar de modales estrechos, barra inferior táctil con `env(safe-area-inset-bottom)`, `100dvh`, `inputmode="decimal"`/`numeric`, inputs `>= 16px` para evitar auto-zoom y objetivos táctiles `>= 44x44px`.
   - **Herramientas del Teléfono (`src/lib/device/`)**: Integra progresivamente (Web APIs / PWA + Capacitor) cámara/escáner QR, confirmación biométrica (`WebAuthn`), geolocalización, `Web Share API`, háptica y cola offline `IndexedDB` (manteniendo cuadre `JSONB`, `RLS` y `POSTED` en servidor).
   - **En Computador (`>= 1024px`)**: Expande progresivamente hacia grillas densas con navegación por teclado (`Tab`, `Enter`, `Ctrl+K`) y vistas divididas.

4. **Control de Modularidad**:
   - Divide modales, tablas y secciones en sub-componentes o `{#snippet}` para que ningún archivo `.svelte` supere las **750 líneas**.
