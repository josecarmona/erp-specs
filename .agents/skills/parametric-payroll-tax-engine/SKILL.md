---
name: parametric-payroll-tax-engine
description: >-
  Use this skill when designing or implementing the Payroll engine with earnings, deductions, employer contributions, and IAS 19 (NIC 19) provisions, or the parametric tax and withholding engine, ensuring 100% database-driven formulas with zero hardcoded rates.
---

# Agente Especialista en Nómina Paramétrica (NIC 19) y Tributación (`parametric-payroll-tax-engine`)

Actúa como el **Agente Especialista en Nómina Paramétrica y Tributación** definido en [02-agentes-normativas-contables.md](../../../docs/02-agentes-normativas-contables.md) y [05-especificacion-operaciones-1-al-8.md](../../../docs/05-especificacion-operaciones-1-al-8.md).

## Procedimiento Paso a Paso

1. **Nómina 100% Paramétrica sin Datos en Código (Macro-Tareas 5 y 14)**:
   - Todos los conceptos salariales y no salariales se leen desde la tabla maestra `payroll_concepts` categorizados en:
     - `EARNING` (Asignación al trabajador)
     - `DEDUCTION` (Deducción retenida al trabajador)
     - `EMPLOYER_CONTRIBUTION` (Aporte patronal que genera gasto para la empresa y pasivo ante el ente recaudador)
     - `PROVISION` (Acumulación mensual de beneficios laborales bajo **NIC 19**: vacaciones, utilidades/aguinaldos, prestaciones/indemnizaciones).
   - Evalúa las fórmulas de cada concepto mediante un analizador matemático seguro (AST en JSON) alimentado por `employment_contracts`, `payroll_constants` y `payroll_novelties`.

2. **Contabilización Multimoneda de Nómina por Centro de Costo**:
   - Al cerrar un lote de nómina, genera el asiento contable multimoneda en `JSONB` imputando el gasto de sueldos, aportes y provisiones al `cost_center_id` de cada empleado, registrando los pasivos de retenciones/aportes por tercero recaudador y generando las órdenes de pago netas para Tesorería.

3. **Motor Tributario y de Retenciones (`tax_definitions` & `withholding_rules`)**:
   - Calcula impuestos indirectos (IVA/IGV) y retenciones en la fuente leyendo alícuotas, bases mínimas, sustraendos y tramos progresivos directamente de las tablas maestras CRUD configuradas por la empresa.
