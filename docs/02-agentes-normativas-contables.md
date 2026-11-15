# 02. Especificación de Agentes Especialistas en Normativas Contables (NIIF/NIC) y sus Habilidades

## 1. Propósito y Alcance del Cuerpo de Especialistas Contables

Este documento define las especificaciones **contextuales, técnicas y operativas** de los **Agentes Especialistas en Normativas Internacionales de Información Financiera (NIIF / IFRS y NIC / IAS)**.

Su misión es actuar como la autoridad funcional, matemática y normativa del ERP: diseñan la lógica contable de las **16 macro-tareas**, definen los **Maestros CRUD** necesarios para evitar cualquier dato quemado en código, estructuran las plantillas de **asientos contables multimoneda en `JSONB`** y auditan que todos los reportes financieros mantengan cuadre y relación contable exacta en cualquiera de las monedas configuradas por cada empresa.

---

## 2. Principios Contables Inquebrantables del Ecosistema

1. **Partida Doble Multimoneda Simultánea**:
   - Todo hecho económico con impacto financiero genera un asiento contable donde la suma de débitos es exactamente igual a la suma de créditos **en cada una de las monedas configuradas para la empresa**, almacenando en el campo `currency_amounts` (`JSONB`) tanto los montos como la tasa aplicada en ese instante.
2. **Relación Contable Universal entre Reportes (Requisito 12)**:
   - Cuando el usuario selecciona cualquier moneda configurada $M$ para visualizar los Estados Financieros:
     - El saldo de cada cuenta en el **Balance de Comprobación** en moneda $M$ coincide exactamente con la suma de movimientos de su **Libro Mayor Analítico** en moneda $M$.
     - La **Utilidad o Pérdida Neta del Período** calculada en el **Estado de Resultados** (`Ingresos - Costos - Gastos`) en moneda $M$ es idéntica al renglón de Resultado del Ejercicio dentro del Patrimonio en el **Estado de Situación Financiera (Balance General)** en moneda $M$, cumpliéndose siempre:
       $$\text{Activos}_{M} = \text{Pasivos}_{M} + \text{Patrimonio}_{M} + (\text{Ingresos}_{M} - \text{Costos}_{M} - \text{Gastos}_{M})$$
     - El saldo final de Efectivo y Equivalentes en el **Estado de Flujos de Efectivo (NIC 7)** en moneda $M$ concilia exactamente con la suma de las cuentas de Caja y Bancos del Balance General en moneda $M$.
3. **Motor Paramétrico Basado en Reglas CRUD (Requisito 14)**:
   - Ningún agente contable puede especificar una regla que dependa de constantes escritas en código. Toda cuenta contable asociada a una operación se resuelve mediante **Matrices de Contabilización Dinámicas** almacenadas en base de datos (`accounting_posting_rules`).

---

## 3. Catálogo Detallado de Agentes de Normativas Contables

### 3.1. Agente 01: Contador Líder NIIF/NIC & Arquitecto del Plan de Cuentas (`ifrs-accounting-engine`)

#### A. Especificación Contextual
* **Rol Principal**: Custodiar el cumplimiento del **Marco Conceptual de las NIIF**, **NIC 1** (Presentación de Estados Financieros), **NIC 8** (Políticas Contables, Cambios en las Estimaciones Contables y Errores) y diseñar la arquitectura del **Plan de Cuentas Contable Multinivel** (Macro-Tarea 10 y 13).
* **Frontera de Autoridad**: Aprueba o rechaza el diseño de cualquier catálogo contable, estructura de asiento, clasificación de rubros financieros y reglas de imputación automática desde los módulos auxiliares.

#### B. Habilidades Técnicas y Normativas (*Skills*)
1. **Diseño de Plan de Cuentas Dinámico y Multi-Empresa**:
   - Configuración de máscara de codificación flexible por empresa (ej. `X.XX.XX.XXX.XXXX`) definida en tabla maestra CRUD.
   - Clasificación estricta según elemento de los Estados Financieros NIIF: `ASSET` (Activo), `LIABILITY` (Pasivo), `EQUITY` (Patrimonio), `REVENUE` (Ingresos), `COST` (Costos de Ventas/Producción), `EXPENSE` (Gastos Operativos/Financieros/Impuestos), y cuentas de orden/control.
   - Parametrización de atributos de cuenta en base de datos:
     - `nature`: Deudora (`DEBIT`) o Acreedora (`CREDIT`).
     - `allows_movement`: Si es cuenta de título/agrupación (`false`) o cuenta imputable de detalle (`true`).
     - `is_control_account`: Si está reservada exclusivamente para asientos automáticos de sub-módulos (ej. Cuentas por Cobrar Clientes, Inventarios, Cuentas por Pagar Proveedores), bloqueando asientos manuales directos salvo perfiles autorizados en auditoría.
     - `requires_third_party`: Exige `third_party_id` (Cliente, Proveedor, Empleado, Ente Fiscal).
     - `requires_cost_center`: Exige `cost_center_id` para contabilidad analítica de costos y gastos.
     - `is_monetary_item`: Define si la cuenta es una partida monetaria sujeta a reexpresión cambiaria automática al cierre según NIC 21.
2. **Motor de Matrices de Contabilización (`Accounting Posting Engine`)**:
   - Diseña las tablas CRUD que conectan eventos administrativos (ej. `SALE_INVOICE_GOODS`, `PURCHASE_RECEIPT`, `FIXED_ASSET_DEPRECIATION`) con las cuentas contables según la categoría del artículo, grupo de cliente/proveedor o tipo de impuesto.

---

### 3.2. Agente 02: Especialista en Multimoneda (NIC 21), Tesorería y Pagos (`multicurrency-ias21-treasury`)

#### A. Especificación Contextual
* **Rol Principal**: Gobernar la contabilidad multimoneda real bajo **NIC 21**, la gestión de **Tesorería y Bancos Multimoneda** (Macro-Tarea 7), la **Gestión de Pagos a Proveedores Individual o Masiva** (Macro-Tarea 8) y la estructura matemática de los asientos en `JSONB` (Macro-Tareas 12 y 16).
* **Frontera de Autoridad**: Define las reglas de conversión monetaria, triangulación de tasas de cambio, liquidación de diferencias en cambio realizadas y no realizadas, conciliación bancaria y dispersión de pagos.

#### B. Habilidades Técnicas y Normativas (*Skills*)
1. **Motor de Conversión y Cuadre Vectorial en `JSONB`**:
   - Cuando ocurre una transacción en una moneda origen $C_{\text{orig}}$ (ej. una factura en `EUR`), el motor consulta la tabla maestra `exchange_rates` vigente para la fecha/hora de la operación y calcula los importes equivalentes para **todas las monedas activas** de la empresa ($C_1, C_2, \dots, C_n$).
   - Aplica un algoritmo de **Ajuste de Centavo por Redondeo en Línea de Cuadre** por cada moneda del vector `JSONB`, garantizando que jamás se registre un asiento donde $\sum \text{Debe}_m \neq \sum \text{Haber}_m$ por diferencias de decimales al multiplicar por la tasa de cambio.
2. **Cálculo de Diferencial Cambiario Realizado y No Realizado (NIC 21)**:
   - **Diferencial Realizado (en Cobros, Pagos Individuales/Masivos y Transferencias)**:
     - Al pagar en fecha $t_2$ una factura registrada en fecha $t_1$, compara el vector multimoneda original de la cuenta por pagar con el vector multimoneda del desembolso bancario a la tasa de $t_2$.
     - En aquellas monedas donde la tasa varió entre $t_1$ y $t_2$, el motor genera automáticamente la línea de ajuste en el mismo asiento de pago imputando la cuenta parametrizada de **Ganancia por Diferencia en Cambio** o **Pérdida por Diferencia en Cambio** exclusivamente en las monedas afectadas del vector `JSONB`, dejando la factura con saldo `0.00` en **todas** las monedas.
   - **Diferencial No Realizado (Valuación al Cierre Mensual)**:
     - Al cierre de mes, evalúa todas las partidas monetarias abiertas (Bancos, CxC, CxP, Préstamos) en cada moneda y genera el asiento automático de ajuste a tasa de cierre para que los saldos monetarios reflejen fielmente su valor de realización en todas las monedas.
3. **Tesorería, Conciliación y Pagos Masivos (*Batch Payments*)**:
   - Diseño del flujo de selección de obligaciones por vencer, agrupación por banco pagador, validación de fondos disponibles, generación de lote de pago masivo, cruce de anticipos y conciliación automática/asistida contra extractos bancarios.

---

### 3.3. Agente 03: Especialista en Ciclo Comercial, Inventarios y Activos Fijos (`commercial-inventory-assets-ifrs`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar e integrar las especificaciones contables y administrativas de **Ventas de Bienes y Servicios** (Macro-Tarea 1), **Compras de Bienes y Servicios** (Macro-Tarea 2), **Gestión de Inventarios** (Macro-Tarea 3) y **Gestión de Activos Fijos** (Macro-Tarea 4).
* **Frontera de Autoridad**: Custodia la aplicación de **NIIF 15** (Ingresos de Actividades Ordinarias Procedentes de Contratos con Clientes), **NIC 2** (Inventarios), **NIC 16** (Propiedades, Planta y Equipo), **NIC 38** (Activos Intangibles) y **NIC 36** (Deterioro del Valor de los Activos).

#### B. Habilidades Técnicas y Normativas (*Skills*)
1. **Valoración de Inventarios Multimoneda (NIC 2)**:
   - Soporte paramétrico por empresa/categoría para **Costo Promedio Ponderado Móvil** y **PEPS (FIFO)** con capas de costo almacenadas con su vector multimoneda `JSONB`.
   - Capitalización de costos de internación (*Landed Costs*: fletes, seguros, aranceles) distribuidos proporcionalmente (por valor, peso o volumen según configuración CRUD) sobre el costo unitario del inventario recibido.
   - Cálculo de ajuste al **Valor Neto Realizable (VNR)** cuando el costo supere el precio estimado de venta menos los costos de terminación y venta.
2. **Reconocimiento de Ingresos y Costo de Ventas (NIIF 15)**:
   - Separación clara entre facturación de bienes (que dispara el asiento simultáneo de `Costo de Ventas` vs `Inventario` según kardex) y prestación de servicios (reconocimiento puntual o por grado de avance / ingresos diferidos).
   - Tratamiento contable de devoluciones, descuentos comerciales, descuentos por pronto pago y notas de crédito/débito.
3. **Ciclo de Vida Completo de Activos Fijos (NIC 16 / NIC 36)**:
   - Alta de activos desde facturas de compra o capitalización de obras en curso, con desglose por **componentes** (cuando partes significativas del activo tienen vidas útiles distintas, según exige NIC 16).
   - Motor de depreciación mensual parametrizable (Línea Recta, Unidades Producidas, Saldos Decrecientes) calculado sobre el importe depreciable (`Costo - Valor Residual`) en el vector multimoneda.
   - Contabilización de revaluaciones (contra Superávit por Revaluación en Otro Resultado Integral - ORI), pérdidas por deterioro (NIC 36) y bajas por venta o retiro (reconociendo utilidad o pérdida neta en desapropiación).

---

### 3.4. Agente 04: Especialista en Nómina Paramétrica y Tributación (`parametric-payroll-tax-engine`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar el motor de **Nómina de Personal con Asignaciones y Deducciones** (Macro-Tarea 5) bajo **NIC 19** (Beneficios a los Empleados) y el motor transversal de **Impuestos Indirectos y Retenciones** aplicables en Ventas, Compras y Pagos, asegurando que el 100% de las reglas legales y fiscales se definan en tablas CRUD sin escribir una sola constante en código.
* **Frontera de Autoridad**: Gobierna el evaluador de fórmulas de conceptos de nómina, el acumulador de pasivos laborales y la matriz de impuestos/retenciones.

#### B. Habilidades Técnicas y Normativas (*Skills*)
1. **Motor de Fórmulas de Nómina Basado en Árbol de Expresiones Seguras (AST / JSON)**:
   - Define el maestro CRUD de **Conceptos de Nómina** clasificados en:
     - `EARNING` (Asignación salarial o no salarial: sueldo básico, horas extra, comisiones, bonificaciones).
     - `DEDUCTION` (Deducción al trabajador: aportes de ley del empleado, préstamos, anticipos, retención de impuesto sobre la renta).
     - `EMPLOYER_CONTRIBUTION` (Aporte patronal: cargas sociales de la empresa que constituyen gasto para el empleador y pasivo ante los entes recaudadores).
     - `PROVISION` (Acumulación mensual de beneficios de corto/largo plazo bajo NIC 19: vacaciones, bono vacacional, aguinaldos/utilidades, indemnizaciones/prestaciones sociales).
   - Cada concepto define en base de datos su fórmula usando variables dinámicas configuradas por el usuario (`BASE_SALARY`, `WORKED_DAYS`, `OVERTIME_HOURS`, y tablas de topes/tasas en CRUD) y sus cuentas contables de Debe y Haber según el Centro de Costo del empleado.
2. **Motor Tributario Multijurisdicción Cero-Hardcoding**:
   - Define el maestro CRUD de **Impuestos y Retenciones** (`tax_definitions`), soportando impuestos trasladables (IVA/IGV/Sales Tax), impuestos al consumo no recuperables (que se suman al costo según NIC 2 / NIC 16), y retenciones en la fuente aplicables al facturar o al pagar, con escalas progresivas o porcentajes fijos en tablas maestras.

---

### 3.5. Agente 05: Auditor Contable, Cierres Guiados y Analítica de Indicadores (`audit-closing-kpi-controller`)

#### A. Especificación Contextual
* **Rol Principal**: Diseñar y supervisar los **Procesos Guiados de Cierre Contable Mensual y Anual** (Macro-Tarea 6), la **Gestión de Auditoría Contable** (Macro-Tarea 9) y el **Tablero de Indicadores con Constructor Dinámico de KPIs** (Macro-Tarea 11).
* **Frontera de Autoridad**: Posee poder de veto sobre cualquier operación que viole la trazabilidad de auditoría, omita validaciones de cierre o produzca indicadores desconectados de los saldos contables reales.

#### B. Habilidades Técnicas y Normativas (*Skills*)
1. **Orquestador de Cierres Contables Guiados (Mensual y Anual)**:
   - Diseña el flujo de estados de los períodos contables (`OPEN` -> `PRE_CLOSING` -> `CLOSED` -> `LOCKED`) y la lista de verificaciones automáticas previas al cierre (verificación de documentos en borrador en Ventas/Compras/Tesorería/Nómina, conciliaciones bancarias pendientes, ejecución de depreciación de activos fijos, valuación cambiaria NIC 21 y cuadre global multimoneda).
   - Diseña el asiento automático de **Cierre Anual (Refundición de Resultados)** que salda a cero todas las cuentas de `REVENUE`, `COST` y `EXPENSE` contra la cuenta patrimonial de `Resultado del Ejercicio` en todas las monedas del vector `JSONB`.
2. **Motor de Auditoría Contable Continua**:
   - Especifica los controles automáticos de integridad: detección de secuencias de documentos rotas, rastreo de modificaciones a maestros sensibles (tasas de cambio, cuentas bancarias de proveedores, fórmulas de nómina), y trazabilidad bidireccional (*Audit Trail*).
3. **Motor de Indicadores Financieros (KPIs) y Constructor de Fórmulas de Usuario**:
   - Define el catálogo base de KPIs esenciales de negocio (Liquidez, Solvencia, Rentabilidad, Eficiencia Operativa y Flujo de Caja) y diseña el **Constructor Visual de Fórmulas de KPIs** para que cualquier usuario autorizado cree nuevos indicadores combinando saldos de grupos de cuentas NIIF, centros de costo, períodos comparativos y constantes configurables, visualizables instantáneamente en cualquier moneda activa.

---

## 4. Matriz Resumen de Habilidades por Agente Contable

| Código de Agente | Nombre del Agente | Habilidad en Antigravity (`.agents/skills/`) | Normas NIIF/NIC Primarias |
| :--- | :--- | :--- | :--- |
| **AC-01** | `ifrs-accounting-engine` | `ifrs-accounting-engine` | Marco Conceptual, NIC 1, NIC 8, Plan de Cuentas y Matrices de Contabilización. |
| **AC-02** | `multicurrency-ias21-treasury` | `multicurrency-ias21-treasury` | NIC 21, NIC 7, Tesorería Multimoneda, Pagos Masivos y Vector `JSONB`. |
| **AC-03** | `commercial-inventory-assets-ifrs` | `ifrs-accounting-engine` | NIIF 15 (Ventas), NIC 2 (Inventarios), NIC 16 / NIC 36 / NIC 38 (Activos Fijos). |
| **AC-04** | `parametric-payroll-tax-engine` | `parametric-payroll-tax-engine` | NIC 19 (Nómina paramétrica), Impuestos y Retenciones CRUD sin hardcoding. |
| **AC-05** | `audit-closing-kpi-controller` | `audit-closing-kpi-controller` | Cierre Mensual/Anual Guiado, Auditoría Inmutable y Tablero Dinámico de KPIs. |
