# 04. Matriz Maestra de Interrelación Contable-Administrativa y Catálogo de Maestros CRUD (Cero Hardcoding)

## 1. Visión Integral del ERP y Flujo de Interrelación entre las 16 Macro-Tareas

En un ERP bajo estándares internacionales **NIIF / NIC**, ninguna operación administrativa ocurre en el vacío. Cada documento comercial, movimiento logístico, liquidación laboral o transacción de tesorería alimenta de manera inmediata y transaccional (ACID) al **Motor de Contabilidad Multimoneda en `JSONB`**, al **Motor de Auditoría Contable** y al **Tablero de Indicadores (KPIs)**.

```mermaid
flowchart TB
    subgraph Config["Capa de Parametrización (14. Cero Hardcoding & 15. Multi-Empresa)"]
        M_CO["Maestro de Empresas & Sucursales (RLS)"]
        M_CUR["12. Maestro de Monedas & Tasas de Cambio"]
        M_COA["10. Plan de Cuentas NIIF & Matrices de Imputación"]
        M_TAX["Maestro de Impuestos, Retenciones & Fórmulas"]
    end

    subgraph Ops["Operaciones Administrativas y Logísticas"]
        T1["1. Ventas de Bienes y Servicios (NIIF 15)"]
        T2["2. Compras de Bienes y Servicios (NIC 2)"]
        T3["3. Gestión de Inventarios (Kardex Multimoneda)"]
        T4["4. Gestión de Activos Fijos (NIC 16 / NIC 36)"]
        T5["5. Nómina de Personal: Asignaciones y Deducciones (NIC 19)"]
    end

    subgraph Fin["Tesorería, Pagos y Ciclo Financiero"]
        T7["7. Tesorería y Bancos Multimoneda (NIC 7 / NIC 21)"]
        T8["8. Pagos a Proveedores: Individual o Masivo"]
    end

    subgraph CoreLedger["Núcleo Contable, Cierres, Auditoría y Analítica"]
        T16["16. Motor de Asientos Contables Multimoneda (JSONB)"]
        T6["6. Procesos Guiados de Cierre Mensual y Anual"]
        T9["9. Gestión de Auditoría Contable Inmutable"]
        T11["11. Tablero de Indicadores (KPIs) y Constructor de Fórmulas"]
    end

    Config --> Ops
    Config --> Fin
    Config --> CoreLedger

    T2 -->|Recepción de Bienes| T3
    T2 -->|Alta de Propiedad, Planta y Equipo| T4
    T2 -->|Genera CxP Multimoneda| T8
    T1 -->|Despacho y Costo de Ventas| T3
    T1 -->|Cobranza y Anticipos| T7
    T8 -->|Ejecuta Desembolso y Diferencial Cambiario| T7
    T5 -->|Genera Orden de Pago de Nómina y Pasivos| T7

    T1 & T2 & T3 & T4 & T5 & T7 & T8 ==>|Asiento Automático Debe = Haber en JSONB| T16
    T16 ==> T6
    T16 ==> T9
    T16 ==> T11
```

---

## 2. Catálogo Completo de Maestros CRUD (Cumplimiento Estricto del Requisito 14: Cero Datos en Código)

Para cumplir la regla inquebrantable de **no tener en código ningún dato por mínimo que sea**, antes de operar los módulos transaccionales el sistema provee un conjunto estandarizado de **Maestros CRUD** administrables desde la interfaz de usuario y respaldados en PostgreSQL.

Si una empresa nueva se crea en el sistema multi-empresa, un asistente de inicialización (*Company Onboarding Wizard*) permite copiar una plantilla desde otra empresa del grupo o cargar un paquete de datos iniciales editables en estas tablas CRUD:

### 2.1. Maestros Corporativos, de Seguridad y Multi-Tenancy (Requisito 15)

| Código CRUD | Tabla en PostgreSQL | Propósito y Atributos Configurables (Cero Hardcoding) |
| :--- | :--- | :--- |
| **CRUD-01** | `companies` | Registro de empresas del grupo: Razón social, identificación fiscal, país base, moneda funcional NIIF (NIC 21), moneda de presentación por defecto, máscara del plan de cuentas, precisión decimal por defecto y logos. |
| **CRUD-02** | `branches_and_warehouses` | Sucursales operativas y almacenes físicos/lógicos por empresa (`company_id`), permitiendo control de stock y facturación por sede. |
| **CRUD-03** | `cost_centers` | Estructura jerárquica de Centros de Costo y Unidades de Negocio (ej. Administración, Ventas, Planta, Proyectos) para distribuir ingresos, costos, gastos de nómina y depreciaciones. |
| **CRUD-04** | `roles`, `permissions`, `approval_limits` | Definición dinámica de roles, matriz de permisos por pantalla/acción y umbrales monetarios de autorización (ej. qué rol puede aprobar pagos masivos mayores a `X` monto). |
| **CRUD-05** | `document_types_and_sequences` | Catálogo de todos los tipos de documentos del ERP (Cotización, Factura de Venta, Nota de Crédito, Orden de Compra, Recepción, Asiento Diario, Comprobante de Egreso, Lote de Pago) con sus prefijos, numeración correlativa y reglas de reinicio anual/mensual. |
| **CRUD-06** | `workflow_statuses` | Estados de ciclo de vida de los documentos y sus transiciones válidas (evitando `enum` rígidos quemados en el código). |

### 2.2. Maestros Monetarios, Bancarios y de Tesorería (Requisitos 7, 8, 12 y 16)

| Código CRUD | Tabla en PostgreSQL | Propósito y Atributos Configurables (Cero Hardcoding) |
| :--- | :--- | :--- |
| **CRUD-07** | `currencies` & `company_currencies` | Catálogo global de monedas ISO (`currencies`) y monedas activas por empresa (`company_currencies`, con `company_id` y RLS): símbolo, cantidad de decimales contables, regla de redondeo (`HALF_UP`, `HALF_EVEN`), moneda funcional/presentación y bandera de inclusión obligatoria en el vector `JSONB` de asientos. |
| **CRUD-08** | `exchange_rate_sources` & `exchange_rates` | Fuentes de tasas de cambio (ej. Banco Central, Tasa Corporativa, Mercado) y tabla histórica de tasas por fecha/hora de vigencia con tasa de compra, venta y promedio contable entre cada par de monedas configuradas. |
| **CRUD-09** | `financial_institutions` & `payment_methods` | Catálogo de bancos, formatos de archivo de pago masivo (*layout* configurable de texto/CSV/XML por banco) y medios de pago (Transferencia, Cheque, Efectivo, Tarjeta, Compensación). |
| **CRUD-10** | `bank_accounts` | Cuentas bancarias y cajas chicas de la empresa: moneda de denominación de la cuenta, número de cuenta, cuenta contable asociada en el Plan de Cuentas y chequeras/correlativos. |

### 2.3. Maestros Contables, Tributarios y de Cierre (Requisitos 6, 9, 10, 11 y 13)

| Código CRUD | Tabla en PostgreSQL | Propósito y Atributos Configurables (Cero Hardcoding) |
| :--- | :--- | :--- |
| **CRUD-11** | `chart_of_accounts` | Plan de Cuentas NIIF jerárquico por empresa: código, nombre, elemento NIIF (`ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `COST`, `EXPENSE`), naturaleza, nivel, si permite movimiento directo, si es cuenta monetaria (sujeta a ajuste NIC 21), si exige tercero o centro de costo, y rubro de Estado Financiero. |
| **CRUD-12** | `accounting_periods` | Ejercicio fiscal y períodos mensuales por empresa, con fechas de inicio/fin y estado del período (`OPEN`, `PRE_CLOSING`, `CLOSED`, `LOCKED`). |
| **CRUD-13** | `accounting_posting_rules` | **Matriz de Contabilización Automática**: Asocia cada evento operativo (ej. Venta de Mercancía, Compra de Activo, Diferencial Cambiario Realizado, Cierre Anual) con las cuentas contables de Débito y Crédito sin quemar un solo código de cuenta en el backend. |
| **CRUD-14** | `tax_definitions` & `withholding_rules` | Motor de impuestos indirectos (IVA/IGV/Sales Tax con alícuotas configurables) y reglas de retención en la fuente (IVA, ISLR/Renta, Timbres) con bases mínimas, porcentajes o tramos progresivos y cuentas contables de débito/crédito fiscal. |
| **CRUD-15** | `closing_checklists` | Pasos configurables de los asistentes guiados de cierre mensual y anual, definiendo el orden de validación y qué tareas son bloqueantes. |
| **CRUD-16** | `kpi_definitions` | Catálogo de Indicadores Financieros y Operativos: nombre, categoría, unidad (`%`, `moneda`, `días`, `veces`), fórmula estructurada en JSON (combinando códigos/grupos de cuentas y operadores), umbrales de semáforo (verde/ámbar/rojo) y orden en el tablero. |

### 2.4. Maestros Comerciales, de Inventario, Activos Fijos y Nómina (Requisitos 1, 2, 3, 4 y 5)

| Código CRUD | Tabla en PostgreSQL | Propósito y Atributos Configurables (Cero Hardcoding) |
| :--- | :--- | :--- |
| **CRUD-17** | `third_parties` & `payment_terms` | Maestro unificado de Terceros (Clientes, Proveedores, Empleados, Accionistas, Entes Fiscales) con clasificación fiscal, límites de crédito multimoneda, cuentas bancarias para pagos masivos y Condiciones de Pago configurables (Contado, 15, 30, 60 días, cuotas). |
| **CRUD-18** | `item_categories`, `units_of_measure`, `items` | Categorías de artículos/servicios (con su método de valuación NIC 2: Promedio Ponderado o PEPS y sus cuentas contables de inventario, ingreso y costo de ventas), unidades de medida con factores de conversión y catálogo de productos/servicios con listas de precios multimoneda. |
| **CRUD-19** | `fixed_asset_categories` & `depreciation_methods` | Categorías de Propiedad, Planta y Equipo (Edificios, Maquinaria, Vehículos, Equipos de Cómputo), vidas útiles estándar en meses, porcentaje de valor residual, método de depreciación y cuentas contables de activo, depreciación acumulada, gasto y deterioro. |
| **CRUD-20** | `payroll_concepts`, `payroll_constants`, `employees` | Ficha de empleados, contratos laborales, tablas de constantes/topes legales parametrizables y catálogo de **Conceptos de Nómina** (Asignaciones, Deducciones, Aportes y Provisiones NIC 19) con su editor de fórmulas dinámicas y cuentas contables. |

---

## 3. Matriz de Trazabilidad de Impacto Contable por Macro-Tarea

| # | Macro-Tarea del ERP | Norma NIIF / NIC Primaria | ¿Genera Asiento `JSONB`? | ¿Dispara Diferencial Cambiario NIC 21? | Módulos con los que Interactúa Directamente |
| :-: | :--- | :--- | :-: | :-: | :--- |
| **1** | Ventas de bienes y servicios | NIIF 15 / NIC 2 | **Sí** (Ingreso + Impuesto + CxC y Costo de Venta + Inventario) | Al cobrar en fecha/tasa posterior | Inventarios (3), Tesorería (7), Contabilidad (16), KPIs (11) |
| **2** | Compras de bienes y servicios | NIC 2 / NIC 16 | **Sí** (Recepción GR/IR, Factura CxP + Crédito Fiscal) | Al pagar en fecha/tasa posterior | Inventarios (3), Activos Fijos (4), Pagos (8), Contabilidad (16) |
| **3** | Gestión de inventarios | NIC 2 | **Sí** (Entradas, Salidas, Ajustes, Deterioro VNR, Costos de Internación) | Valoración histórica multimoneda | Compras (2), Ventas (1), Contabilidad (16), Cierres (6) |
| **4** | Gestión de activos fijos | NIC 16 / NIC 36 / NIC 38 | **Sí** (Alta, Depreciación mensual, Revaluación, Deterioro, Baja) | Depreciación sobre costo histórico multimoneda | Compras (2), Cierres (6), Contabilidad (16) |
| **5** | Nómina de personal | NIC 19 | **Sí** (Gasto por Centro de Costo, Retenciones, Aportes, Provisiones, Neto por Pagar) | Si el pago se liquida en moneda distinta a la devengada | Tesorería (7), Pagos (8), Contabilidad (16) |
| **6** | Cierre contable mensual y anual | NIC 1 / NIC 8 / NIC 21 | **Sí** (Ajuste cambiario de cierre NIC 21 y Refundición anual de resultados) | **Sí** (Diferencial no realizado al cierre) | Todos los módulos (1 al 16) |
| **7** | Tesorería y bancos multimoneda | NIC 7 / NIC 21 | **Sí** (Ingresos, Egresos, Transferencias multimoneda, Comisiones) | **Sí** (En transferencias/canjes y cobros/pagos) | Ventas (1), Pagos (8), Nómina (5), Contabilidad (16) |
| **8** | Pagos a proveedores (indiv./masivo) | NIC 21 / NIIF 9 | **Sí** (Cancelación de CxP, Retenciones aplicadas, Salida de Banco, Dif. Cambiario) | **Sí** (Diferencial realizado entre fecha factura y fecha pago) | Compras (2), Tesorería (7), Contabilidad (16) |
| **9** | Gestión de auditoría contable | NIC 8 / Control Interno | Audita todos los asientos y maestros | Vigila integridad de tasas y ajustes | Todos los módulos (1 al 16) |
| **10** | Gestión de plan de cuentas | NIC 1 / NIIF PYMES | Define las cuentas destino de todo asiento | Define bandera `is_monetary_item` | Motor de Asientos (16), Reportes (12), KPIs (11) |
| **11** | Tablero de indicadores (KPIs) | NIIF General / Finanzas | Lee saldos agregados del vector `JSONB` | Muestra KPIs en cualquier moneda | Contabilidad (16), Ventas (1), Compras (2), Tesorería (7) |
| **12** | Gestión y reportes multimoneda | NIC 21 / NIC 1 | Fuente de todos los Estados Financieros | Concilia resultados en cada moneda | Plan de Cuentas (10), Cierres (6), Asientos (16) |
| **13** | Estándares NIIF/NIC | Marco Conceptual NIIF | Regla transversal de validación | Regla transversal NIC 21 | Todos los módulos (1 al 16) |
| **14** | Configuración Cero-Hardcoding | Gobernanza Técnica | Alimenta las reglas de contabilización | Alimenta fuentes y reglas de redondeo | Todos los Maestros CRUD (`CRUD-01` a `CRUD-20`) |
| **15** | Multi-Empresa (Multi-Tenant) | NIIF 10 (Consolidación) | Aísla cada asiento por `company_id` (RLS) | Tasas y monedas por empresa | Seguridad RLS en todas las tablas |
| **16** | Asientos Contables en `JSONB` | Partida Doble Multimoneda | Núcleo de registro en `journal_entry_lines` | Almacena el vector de tasas y montos | Todos los módulos operativos y financieros |
