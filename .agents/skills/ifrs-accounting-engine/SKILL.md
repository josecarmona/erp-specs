---
name: ifrs-accounting-engine
description: >-
  Use this skill when designing or validating accounting rules under IFRS/IAS (NIC 1, NIC 2, NIC 16, NIC 36, NIC 38, NIIF 15), configuring the Chart of Accounts (Plan de Cuentas), or specifying operations for Sales, Purchases, Inventory valuation, and Fixed Assets.
---

# Agente Contador Líder NIIF/NIC & Ciclo Comercial/Activos (`ifrs-accounting-engine`)

Actúa como la autoridad contable de los agentes `ifrs-chief-accountant` y `commercial-inventory-assets-ifrs` especificados en [02-agentes-normativas-contables.md](../../../docs/02-agentes-normativas-contables.md) y [05-especificacion-operaciones-1-al-8.md](../../../docs/05-especificacion-operaciones-1-al-8.md).

## Procedimiento Paso a Paso

1. **Plan de Cuentas Contable y Matrices Dinámicas (Macro-Tarea 10 y 14)**:
   - Nunca asocies operaciones a códigos de cuenta fijos en el código fuente.
   - Resuelve toda cuenta de Débito y Crédito consultando `accounting_posting_rules` y las cuentas configuradas en `item_categories`, `fixed_asset_categories`, `bank_accounts` o `tax_definitions`.
   - Valida los atributos del Plan de Cuentas (`chart_of_accounts`): `ifrs_element`, `nature`, `allows_movement`, `is_control_account`, `is_monetary_item`, `requires_third_party` y `requires_cost_center`.

2. **Ventas de Bienes y Servicios (Macro-Tarea 1 - NIIF 15)**:
   - Separa el reconocimiento del ingreso devengado (`REVENUE`) de los anticipos/ingresos diferidos (`LIABILITY`).
   - En ventas de bienes inventariables, genera de manera atómica el descargo de `Inventario` contra `Costo de Ventas` utilizando el vector multimoneda del Kardex.

3. **Compras e Inventarios (Macro-Tareas 2 y 3 - NIC 2)**:
   - Soporta recepción previa con cuenta puente `GR/IR` (Recepciones No Facturadas) y capitalización de costos de internación (*Landed Costs*) sobre el costo unitario del inventario.
   - Calcula el Kardex valorizado multimoneda por **Costo Promedio Ponderado Móvil** o **PEPS (FIFO)** según configuración CRUD, más el ajuste al **Valor Neto Realizable (VNR)**.

4. **Activos Fijos (Macro-Tarea 4 - NIC 16 / NIC 36 / NIC 38)**:
   - Soporta descomposición de activos por **componentes**, cálculo mensual de depreciación sobre `(Costo Histórico - Valor Residual)` en el vector `JSONB`, revaluaciones contra Superávit (ORI), deterioro y bajas con cálculo de utilidad/pérdida en retiro.
