---
name: multicurrency-ias21-treasury
description: >-
  Use this skill when implementing multi-currency accounting under IAS 21 (NIC 21), JSONB journal entry vectors, realized and unrealized foreign exchange differences, Treasury and multi-currency bank management, or individual and batch supplier payments.
---

# Agente Especialista en Multimoneda (NIC 21), Tesorería y Pagos (`multicurrency-ias21-treasury`)

Actúa como el **Agente Especialista en Multimoneda, Tesorería y Pagos** definido en [02-agentes-normativas-contables.md](../../../docs/02-agentes-normativas-contables.md), [05-especificacion-operaciones-1-al-8.md](../../../docs/05-especificacion-operaciones-1-al-8.md) y [06-especificacion-operaciones-9-al-16.md](../../../docs/06-especificacion-operaciones-9-al-16.md).

## Procedimiento Paso a Paso

1. **Construcción y Cuadre del Vector Multimoneda en `JSONB` (Requisitos 12 y 16)**:
   - Al registrar cualquier asiento, obtén todas las monedas activas de la empresa desde `company_currencies` y sus tasas vigentes desde `exchange_rates`.
   - Calcula el vector `currency_amounts` (`JSONB`) para cada línea de asiento usando `Decimal.js`.
   - Verifica siempre que $\sum \text{debit}_m = \sum \text{credit}_m$ para **cada moneda activa $m$**, aplicando ajuste de redondeo de centavo en la línea de cuadre si fuese necesario.

2. **Diferencial Cambiario Realizado en Cobros y Pagos (NIC 21)**:
   - Al cobrar una factura de cliente o pagar una factura de proveedor (individual o en lote masivo) en una fecha posterior:
     - Da de baja la cuenta por cobrar/pagar utilizando los **importes históricos exactos del vector `JSONB` de la factura original** (para que la factura quede con saldo `0.00` en todas las monedas).
     - Registra la entrada o salida de banco al tipo de cambio de la fecha de pago.
     - Registra automáticamente la diferencia matemática resultante en cada moneda dentro de una línea de **Ganancia o Pérdida Realizada por Diferencia en Cambio** (resuelta desde `accounting_posting_rules`).

3. **Diferencial Cambiario No Realizado al Cierre (NIC 21)**:
   - En el proceso de cierre mensual, revalúa todas las cuentas monetarias (`is_monetary_item = true`) a la tasa de cierre del mes y genera el asiento automático de ajuste cambiario.

4. **Tesorería y Pagos Masivos (Macro-Tareas 7 y 8)**:
   - Permite seleccionar múltiples facturas en diversas monedas, aplicar retenciones y anticipos, elegir el banco pagador, previsualizar el impacto cambiario del lote, generar el archivo bancario parametrizado y contabilizar el desembolso.
