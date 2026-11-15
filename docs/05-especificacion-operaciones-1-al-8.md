# 05. Especificación Individual en Profundidad de las Operaciones Contables y Administrativas (Macro-Tareas 1 a 8)

Este documento detalla las especificaciones operativas, administrativas, normativas (NIIF/NIC) y contables (esquema de asientos multimoneda en `JSONB`) de las primeras **8 Macro-Tareas del ERP**.

---

## Macro-Tarea 1: Ventas de Bienes y Servicios (NIIF 15 / NIC 2 / NIC 21)

### 1.1. Flujo Administrativo y Documentos Relacionados
1. **Cotización / Presupuesto Comercial (`QUOTE`)**: Registro de propuesta en cualquiera de las monedas activas del cliente. No genera asiento contable ni compromete inventario físico.
2. **Pedido de Venta (`SALES_ORDER`)**: Valida automáticamente el límite de crédito multimoneda del cliente en `third_parties`, verifica disponibilidad en `branches_and_warehouses` y genera una **reserva lógica de stock**.
3. **Nota de Entrega / Despacho (`DELIVERY_NOTE`)**: Descarga el inventario físico del almacén y transfiere el control del bien al cliente (Hito de cumplimiento de obligación de desempeño bajo **NIIF 15**).
4. **Factura de Venta (`SALES_INVOICE`)**: Reconoce el ingreso ordinario, los impuestos trasladados (`tax_definitions`), la cuenta por cobrar al cliente y, si no se emitió despacho previo, ejecuta simultáneamente la salida de inventario y el reconocimiento del costo de ventas.
5. **Notas de Crédito y Débito Comerciales (`CREDIT_NOTE` / `DEBIT_NOTE`)**: Por devolución física de mercancía (reingresando al Kardex al costo original de salida), descuento posterior o ajuste de precio.
6. **Recibo de Cobranza y Registro de Retenciones de Clientes (`CUSTOMER_RECEIPT`)**: Cancela total o parcialmente la factura en la misma u otra moneda, registra los comprobantes de retención fiscal recibidos del cliente y calcula automáticamente el diferencial cambiario realizado (NIC 21).

### 1.2. Maestros CRUD Requeridos (Cero Hardcoding)
* `third_parties` (Clientes y su perfil tributario), `payment_terms`, `items`, `item_categories` (con cuentas contables mapeadas), `price_lists`, `tax_definitions`, `withholding_rules`, `currencies`, `exchange_rates`, `document_types_and_sequences`.

### 1.3. Especificación de Asientos Contables Multimoneda (`JSONB`)

#### A. Emisión de Factura de Venta de Bienes (con Costo de Ventas Integrado)
Al aprobar una factura de venta en moneda transaccional (ej. `USD` por `1,000.00` + Impuesto configurado del `16%` = `1,160.00`, con costo en Kardex de `600.00`), el motor toma el snapshot de tasas de `exchange_rates` para todas las monedas configuradas de la empresa (ej. `USD`, `EUR`, `VES`) y genera:

| Línea | Cuenta Contable (Resuelta vía `accounting_posting_rules`) | Tercero / C. Costo | Vector `currency_amounts` (`JSONB`) - Debe / Haber |
| :-: | :--- | :--- | :--- |
| 1 | **Cuentas por Cobrar Comerciales** (`ASSET` - Control) | Cliente (`third_party_id`) | `{"USD": {"debit": 1160.00, "credit": 0.00, "rate": 1.0}, "EUR": {"debit": 1067.20, "credit": 0.00, "rate": 0.92}, "VES": {"debit": 52200.00, "credit": 0.00, "rate": 45.00}}` |
| 2 | **Ingresos por Venta de Bienes** (`REVENUE` - NIIF 15) | C. Costo Comercial | `{"USD": {"debit": 0.00, "credit": 1000.00, "rate": 1.0}, "EUR": {"debit": 0.00, "credit": 920.00, "rate": 0.92}, "VES": {"debit": 0.00, "credit": 45000.00, "rate": 45.00}}` |
| 3 | **Impuesto Débito Fiscal por Pagar** (`LIABILITY`) | Ente Fiscal | `{"USD": {"debit": 0.00, "credit": 160.00, "rate": 1.0}, "EUR": {"debit": 0.00, "credit": 147.20, "rate": 0.92}, "VES": {"debit": 0.00, "credit": 7200.00, "rate": 45.00}}` |
| 4 | **Costo de Ventas de Mercancías** (`COST` - NIC 2) | C. Costo Comercial | `{"USD": {"debit": 600.00, "credit": 0.00, "rate": 1.0}, "EUR": {"debit": 552.00, "credit": 0.00, "rate": 0.92}, "VES": {"debit": 27000.00, "credit": 0.00, "rate": 45.00}}` |
| 5 | **Inventario de Mercancías** (`ASSET` - Control) | Almacén / Categoría | `{"USD": {"debit": 0.00, "credit": 600.00, "rate": 1.0}, "EUR": {"debit": 0.00, "credit": 552.00, "rate": 0.92}, "VES": {"debit": 0.00, "credit": 27000.00, "rate": 45.00}}` |

#### B. Cobro de Factura en Fecha Posterior con Retención y Diferencial Cambiario (NIC 21)
Si el cliente paga días después cuando la tasa de `VES` subió de `45.00` a `48.00` por `USD`:
* **Debe**: Banco / Caja (al tipo de cambio del día de cobro: `48.00` en `VES`).
* **Debe**: Impuestos Retenidos por Clientes (Anticipo de ISLR / Retención IVA según comprobante).
* **Haber**: Cuentas por Cobrar Comerciales (se descarga por el **importe exacto del vector original de la factura**, dejando el saldo de la factura en `0.00` en todas las monedas).
* **Haber / Debe**: Ganancia o Pérdida Realizada por Diferencia en Cambio (NIC 21), registrada automáticamente en las monedas del vector donde la tasa varió (`3,480.00 VES` de ganancia cambiaria en la columna `VES`, y `0.00` en `USD`).

---

## Macro-Tarea 2: Compras de Bienes y Servicios (NIC 2 / NIC 16 / NIC 21)

### 2.1. Flujo Administrativo y Documentos Relacionados
1. **Requisición Interna de Compra (`PURCHASE_REQUISITION`)**: Solicitud originada por un departamento o centro de costo, sujeta a flujo de aprobación RBAC según monto.
2. **Orden de Compra (`PURCHASE_ORDER`)**: Compromiso comercial enviado al proveedor con precios, moneda, condiciones de pago e impuestos estimados.
3. **Nota de Recepción de Almacén / Conformidad de Servicio (`GOODS_RECEIPT`)**: Verifica cantidades recibidas contra la Orden de Compra. Ingresa las unidades al Kardex y contabiliza la provisión de **Facturas por Recibir (GR/IR - Goods Received / Invoice Received)**.
4. **Factura de Compra de Proveedor (`SUPPLIER_INVOICE`)**: Cruza en tres vías (*3-Way Match*: Orden de Compra <-> Recepción <-> Factura). Cancela el pasivo transitorio GR/IR, reconoce el Crédito Fiscal y constituye la **Cuenta por Pagar al Proveedor** lista para Tesorería.
5. **Liquidación de Costos de Internación / Nacionalización (`LANDED_COST_VOUCHER`)**: Permite asociar facturas de fletes internacionales, seguro marítimo, aranceles aduanales y almacenaje a una recepción de importación, incrementando el costo unitario del inventario en Kardex conforme a la **NIC 2 (párrafo 11)** sin afectar las unidades físicas.
6. **Comprobantes de Retención al Proveedor (`WITHHOLDING_VOUCHER`)**: Cálculo automático de retenciones de impuestos según las reglas configuradas en `withholding_rules` (al momento del registro de la factura o al momento del pago según parametría legal).

### 2.2. Especificación de Asientos Contables Multimoneda (`JSONB`)
* **En la Recepción (`GOODS_RECEIPT`)**:
  - **Debe**: Inventario de Mercancías / Materia Prima (`ASSET`) o Activo Fijo en Tránsito (`ASSET`).
  - **Haber**: Recepciones de Compras No Facturadas - Cuenta Puente GR/IR (`LIABILITY`).
* **En la Factura del Proveedor (`SUPPLIER_INVOICE`)**:
  - **Debe**: Recepciones de Compras No Facturadas - Cuenta Puente GR/IR (si hubo recepción previa) o Gasto/Activo directo (si es un servicio o compra directa).
  - **Debe**: Impuesto Crédito Fiscal Recuperable (`ASSET`).
  - **Haber**: Retenciones por Enterar al Fisco (`LIABILITY` - si la jurisdicción exige retener en la causación).
  - **Haber**: Cuentas por Pagar Comerciales a Proveedores (`LIABILITY` - Control).

---

## Macro-Tarea 3: Gestión de Inventarios (NIC 2)

### 3.1. Operaciones Administrativas y Logísticas de Inventario
1. **Entradas de Inventario**: Por recepción de compra, devolución de cliente o entrada de producción terminada.
2. **Salidas de Inventario**: Por despacho de venta, consumo interno de centro de costo (papelería, repuestos) o merma/desperdicio.
3. **Transferencias entre Almacenes / Sucursales**: Movimiento en dos pasos (`Salida a Inventario en Tránsito` -> `Recepción en Almacén Destino`) para trazabilidad de custodia.
4. **Toma Física de Inventario y Ajuste por Conteo (`STOCK_COUNT_ADJUSTMENT`)**: Congelamiento lógico de saldos teóricos, carga de conteo ciego desde móvil/lector, generación de diferencias y contabilización automática de sobrantes o faltantes.
5. **Ajuste por Deterioro al Valor Neto Realizable - VNR (`NRV_VALUATION_ADJUSTMENT`)**: En cumplimiento de la **NIC 2 (párrafos 28-33)**, compara el costo contable en libros de cada ítem con su Valor Neto Realizable estimado y registra la provisión por desvalorización de inventarios.

### 3.2. Motor Matemático de Kardex Valorizado Multimoneda
* El Kardex almacena en cada movimiento (`inventory_movements`) el vector `unit_cost_currencies JSONB` y `total_cost_currencies JSONB`.
* **Costo Promedio Ponderado Móvil Multimoneda**:
  $$\text{Nuevo Costo Unitario}_{m} = \frac{\text{Valor Existencia Actual}_{m} + \text{Valor Entrada}_{m}}{\text{Cantidad Actual} + \text{Cantidad Entrada}} \quad \forall m \in \text{Monedas}$$
* **PEPS / FIFO Multimoneda**: Mantiene una cola de capas de entrada (`inventory_cost_layers`) con su cantidad remanente y su vector `JSONB` de costo original en cada moneda, consumiendo primero las capas más antiguas en cada salida.

---

## Macro-Tarea 4: Gestión de Activos Fijos (NIC 16 / NIC 36 / NIC 38)

### 4.1. Operaciones del Ciclo de Vida del Activo Fijo
1. **Alta e Incorporación de Activo (`ASSET_ACQUISITION`)**:
   - Creación de la ficha del activo desde una Factura de Compra o por capitalización de una Obra en Curso, asignando código único/etiqueta QR, ubicación física, centro de costo responsable, categoría (`fixed_asset_categories`) y descomposición por **componentes significativos** (NIC 16 p. 43).
2. **Cálculo y Contabilización de Depreciación/Amortización Mensual (`MONTHLY_DEPRECIATION`)**:
   - Para cada componente activo en estado `IN_USE`, calcula la cuota mensual según el método configurado en su maestro CRUD:
     $$\text{Cuota Línea Recta}_{m} = \frac{\text{Costo Histórico}_{m} - \text{Valor Residual}_{m}}{\text{Vida Útil Total en Meses}}$$
   - **Asiento Contable Multimoneda**:
     - **Debe**: Gasto por Depreciación de Propiedad, Planta y Equipo (imputado al `cost_center_id` donde está asignado el activo).
     - **Haber**: Depreciación Acumulada de Propiedad, Planta y Equipo (cuenta correctora de activo).
3. **Mejoras y Adiciones Capitalizables (`ASSET_IMPROVEMENT`)**: Incrementan el valor en libros multimoneda y recalculan prospectivamente la vida útil remanente (NIC 8).
4. **Revaluación y Deterioro de Valor (`REVALUATION` / `IMPAIRMENT` - NIC 16 y NIC 36)**:
   - Permite registrar avalúos técnicos incrementando el valor contra **Superávit por Revaluación (Patrimonio - ORI)** o reconociendo pérdidas por deterioro de valor en resultados.
5. **Baja por Venta, Siniestro o Desincorporación (`ASSET_DISPOSAL`)**:
   - Da de baja el costo original del activo y el 100% de su depreciación acumulada y deterioro acumulado en el vector `JSONB`, reconociendo la **Utilidad o Pérdida en Venta/Retiro de Activos** por la diferencia neta.

---

## Macro-Tarea 5: Nómina de Personal con Asignaciones y Deducciones (NIC 19)

### 5.1. Arquitectura del Motor Paramétrico de Nómina
Para cumplir con la **NIC 19 (Beneficios a los Empleados)** y el principio de **Cero Hardcoding**, el módulo de nómina opera mediante 4 maestros CRUD interconectados:
1. **Empleados y Contratos (`employees` & `employment_contracts`)**: Datos laborales, cargo, centro de costo, banco/cuenta del trabajador, salario base pactado y moneda de referencia del contrato.
2. **Constantes y Tablas de Ley (`payroll_constants` & `payroll_tax_brackets`)**: Salario mínimo referencial, unidad tributaria, topes de seguridad social, factores de horas extra/nocturnas/feriados y tramos de retención de impuesto a la renta.
3. **Catálogo de Conceptos de Nómina (`payroll_concepts`)**:
   - Cada concepto define su tipo (`EARNING`, `DEDUCTION`, `EMPLOYER_CONTRIBUTION`, `PROVISION`), su expresión matemática evaluable en un *sandbox* seguro (ej. `BASE_SALARY / 30 * WORKED_DAYS`), si forma parte de la base salarial integral para prestaciones/vacaciones, y sus cuentas contables de Débito y Crédito.
4. **Novedades del Período (`payroll_novelties`)**: Carga individual o masiva de inasistencias, horas extra, comisiones de venta, bonos, préstamos otorgados y descuentos judiciales.

### 5.2. Flujo de Liquidación y Asiento Contable de Nómina (`JSONB`)
Al procesar un lote de nómina (Quincenal, Semanal o Mensual):
1. **Pre-nómina interactiva**: El usuario revisa los recibos calculados por trabajador y puede auditar el desglose paso a paso de cómo se evaluó la fórmula de cada asignación y deducción.
2. **Aprobación y Contabilización**: Genera un asiento contable consolidado o detallado por trabajador y centro de costo:
   - **Debe**: Gastos de Sueldos, Salarios y Asignaciones (`EXPENSE` - por cada Centro de Costo).
   - **Debe**: Gastos por Aportes Patronales a la Seguridad Social (`EXPENSE` - por Centro de Costo).
   - **Debe**: Gastos por Provisiones de Beneficios Laborales NIC 19 (`EXPENSE` - Vacaciones, Aguinaldos/Utilidades, Prestaciones/Indemnizaciones).
   - **Haber**: Retenciones Laborales e Impuestos por Enterar (`LIABILITY` - por cada ente recaudador).
   - **Haber**: Cuentas por Cobrar a Empleados / Préstamos (`ASSET` - descuento de cuotas de préstamos).
   - **Haber**: Aportes Patronales por Pagar (`LIABILITY`).
   - **Haber**: Provisiones de Beneficios a Empleados por Pagar (`LIABILITY` - NIC 19).
   - **Haber**: Nómina neta por Pagar (`LIABILITY` - Control), dejando listas las órdenes de pago para dispersión bancaria masiva en Tesorería.

---

## Macro-Tarea 6: Procesos Guiados de Cierre Contable Mensual y Anual (NIC 1 / NIC 8 / NIC 21)

### 6.1. Asistente Guiado de Cierre Mensual (*Monthly Closing Wizard*)
El sistema presenta una interfaz paso a paso donde cada etapa valida automáticamente la integridad de los sub-módulos antes de permitir el avance:
1. **Paso 1 — Corte de Documentos Operativos**: Verifica que no existan facturas de venta, recepciones, facturas de compra, lotes de nómina o pagos en estado `DRAFT` o `PENDING_POSTING` dentro del rango de fechas del mes. Si existen, permite anularlos o mover su fecha al período siguiente abierto.
2. **Paso 2 — Conciliación de Sub-Módulos vs. Libro Mayor**: Ejecuta una verificación automática comprobando que la suma de saldos auxiliares de Cuentas por Cobrar, Cuentas por Pagar, Inventarios (Kardex) y Bancos sea idéntica al saldo de sus respectivas cuentas de control en el Mayor en **todas las monedas configuradas**.
3. **Paso 3 — Ejecución de Depreciaciones y Amortizaciones (NIC 16 / NIC 38)**: Verifica o dispara el asiento mensual de depreciación de todos los activos fijos activos en el período.
4. **Paso 4 — Reexpresión / Ajuste Cambiario de Cierre (NIC 21)**:
   - Solicita confirmar las **Tasas de Cambio de Cierre del Mes** en `exchange_rates`.
   - Para todas las cuentas marcadas como `is_monetary_item = true` (Bancos, CxC, CxP, Obligaciones Financieras), recalcula el saldo equivalente a tasa de cierre y genera el **Asiento Automático de Diferencial Cambiario No Realizado** en el vector `JSONB`.
5. **Paso 5 — Verificación Global de Cuadre y Bloqueo de Período**:
   - Comprueba que $\sum \text{Debe}_m = \sum \text{Haber}_m$ en todos los asientos del mes para todas las monedas.
   - Cambia el estado de `accounting_periods` a `CLOSED`, impidiendo por *trigger* de base de datos cualquier inserción o modificación con fecha de ese mes.

### 6.2. Asistente Guiado de Cierre Anual (*Annual Fiscal Closing Wizard*)
1. Verifica que los 12 períodos mensuales del ejercicio fiscal estén en estado `CLOSED`.
2. Calcula e imputa (según parametría) la provisión final de Impuesto a las Ganancias (**NIC 12**) y Reservas Legales/Estatutarias.
3. Genera automáticamente el **Asiento de Refundición de Cuentas de Resultado (Cierre del Ejercicio)**:
   - Debita el saldo total anual de todas las cuentas de `REVENUE` (Ingresos) en cada moneda del vector `JSONB`.
   - Acredita el saldo total anual de todas las cuentas de `COST` y `EXPENSE` (Costos y Gastos) en cada moneda del vector `JSONB`.
   - Registra la diferencia neta en la cuenta patrimonial configurada de **Utilidad o Pérdida del Ejercicio**, dejando todas las cuentas de resultados en `0.00` para el inicio del nuevo año fiscal.

---

## Macro-Tarea 7: Gestión de Tesorería y Bancos Multimoneda (NIC 7 / NIC 21)

### 7.1. Operaciones de Tesorería
1. **Gestión de Cuentas Bancarias y Cajas en Múltiples Monedas**: Cada cuenta bancaria tiene su moneda nativa (`bank_currency_code`), pero su contabilidad se lleva en todo el vector multimoneda de la empresa.
2. **Ingresos y Egresos No Comerciales**: Aportes de capital, cobro/pago de préstamos bancarios, pago de servicios públicos, impuestos o comisiones bancarias.
3. **Transferencias Interbancarias y Compra/Venta de Divisas (Arbitraje Cambiario)**:
   - Permite transferir fondos de un Banco en Moneda A (ej. `USD`) a un Banco en Moneda B (ej. `VES` o `EUR`) especificando la tasa de negociación pactada en la operación.
   - El motor compara la tasa pactada en el canje contra la tasa contable del saldo del banco origen y contabiliza automáticamente la **Ganancia o Pérdida por Diferencial Cambiario / Negociación de Divisas** en el vector `JSONB`.
4. **Gestión de Anticipos de Clientes y a Proveedores**: Registro de cobros o pagos anticipados en cuentas de pasivo/activo de anticipos, listos para ser cruzados posteriormente contra facturas definitivas.
5. **Conciliación Bancaria Asistida**: Importación de estados de cuenta bancarios (CSV, OFX, MT940, Excel parametrizable), emparejamiento automático por referencia/monto/fecha, generación en un clic de notas de débito por comisiones bancarias o impuestos a las transacciones financieras, y emisión del Acta de Conciliación Bancaria.

---

## Macro-Tarea 8: Gestión de Pagos a Proveedores Individual o Masiva

### 8.1. Flujo de Programación y Ejecución de Pagos (Individual y *Batch*)
1. **Selección y Propuesta de Pago (`PAYMENT_PROPOSAL`)**:
   - Filtro inteligente de facturas de proveedores pendientes por rango de vencimiento, proveedor, prioridad, sucursal o moneda de origen.
   - Permite seleccionar una sola factura (**Pago Individual**) o cientos de facturas de múltiples proveedores (**Pago Masivo / Lote**).
2. **Simulación Multimoneda y Aplicación de Retenciones / Anticipos**:
   - El tesorero elige la **Cuenta Bancaria Pagadora** (que puede estar en la misma moneda de las facturas o en una moneda distinta) y la **Tasa de Cambio de Liquidación**.
   - El sistema deduce automáticamente las retenciones pendientes de aplicar (`withholding_rules`), permite aplicar anticipos previos dados al proveedor y muestra en pantalla el **Diferencial Cambiario Realizado (NIC 21)** que se generará por cada factura incluida en el lote.
3. **Aprobación Multinivel (RBAC) y Dispersión**:
   - Según el monto total del lote, exige autorización electrónica de los roles configurados en `approval_limits`.
   - Al ejecutar el lote:
     1. Genera el archivo de texto/XML bancario según la plantilla configurada en `financial_institutions` para carga en la banca en línea.
     2. Contabiliza los comprobantes de egreso y asientos `JSONB` (cancelando la CxP al costo histórico de cada factura, dando salida al banco a la tasa del día y registrando la diferencia en cambio en las monedas donde hubo fluctuación).
     3. Genera los comprobantes PDF de pago y certificados de retención listos para descarga o envío al proveedor.
