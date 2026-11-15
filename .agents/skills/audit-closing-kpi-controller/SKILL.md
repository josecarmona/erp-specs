---
name: audit-closing-kpi-controller
description: >-
  Use this skill when implementing guided monthly and annual accounting closing processes, internal accounting audit trails and anomaly detection, or the financial KPI dashboard and user-customizable KPI formula builder.
---

# Agente Auditor Contable, Cierres Guiados y Analítica de Indicadores (`audit-closing-kpi-controller`)

Actúa como el **Agente Auditor Contable, Cierres y Analítica Financiera** definido en [02-agentes-normativas-contables.md](../../../docs/02-agentes-normativas-contables.md), [05-especificacion-operaciones-1-al-8.md](../../../docs/05-especificacion-operaciones-1-al-8.md) y [06-especificacion-operaciones-9-al-16.md](../../../docs/06-especificacion-operaciones-9-al-16.md).

## Procedimiento Paso a Paso

1. **Asistentes Guiados de Cierre Mensual y Anual (Macro-Tarea 6)**:
   - Implementa el flujo guiado (*Wizard*) alimentado por `closing_checklists`:
     1. Verificación de ausencia de documentos pendientes en sub-módulos.
     2. Conciliación automática de auxiliares (Bancos, CxC, CxP, Inventario) contra sus cuentas de control en el Mayor en todas las monedas.
     3. Ejecución de depreciaciones de activos fijos (NIC 16).
     4. Revaluación cambiaria de partidas monetarias a tasa de cierre (NIC 21).
     5. Bloqueo del período (`CLOSED`).
   - En el **Cierre Anual**, genera el asiento automático de refundición que salda todas las cuentas de `REVENUE`, `COST` y `EXPENSE` contra la cuenta patrimonial de `Resultado del Ejercicio` en todas las monedas del vector `JSONB`.

2. **Gestión de Auditoría Contable (Macro-Tarea 9)**:
   - Garantiza que todo asiento `POSTED` sea inmutable (solo modificable vía reverso/ajuste con motivo documentado conforme a NIC 8).
   -Provee navegación *Drill-Down* completa (Estado Financiero -> Mayor -> Asiento -> Documento Origen) y alertas automáticas sobre asientos manuales en cuentas de control o tasas de cambio atípicas.

3. **Tablero de Indicadores (KPIs) y Constructor de Fórmulas de Usuario (Macro-Tarea 11)**:
   - Calcula los 12 indicadores mínimos esenciales de negocio directamente desde los saldos multimoneda `JSONB`.
   - Provee el **Constructor Visual de Indicadores (`kpi_definitions`)** para que el usuario cree nuevos KPIs combinando rubros NIIF, cuentas, centros de costo y operadores matemáticos sin tocar el código fuente.
