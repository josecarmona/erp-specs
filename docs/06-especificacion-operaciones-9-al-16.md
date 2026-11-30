# 06. Especificación Individual en Profundidad de las Operaciones Contables y Administrativas (Macro-Tareas 9 a 16)

Este documento detalla las especificaciones operativas, normativas (NIIF/NIC) y técnicas de las **Macro-Tareas 9 a 16**, que conforman el núcleo de gobernanza contable, analítica de indicadores, multimoneda real en `JSONB`, cero hardcoding y aislamiento multi-empresa.

---

## Macro-Tarea 9: Gestión de Auditoría Contable

### 9.1. Arquitectura de Control Interno y Pista de Auditoría Inmutable (*Audit Trail*)
1. **Inmutabilidad de Asientos Contabilizados (NIC 8)**:
   - Una vez que un asiento contable pasa a estado `POSTED`, queda bloqueado a nivel de base de datos mediante un *trigger* PL/pgSQL (`BEFORE UPDATE OR DELETE ON journal_entries`).
   - Cualquier anulación o corrección exige un **Asiento de Reverso Automático** (invirtiendo los débitos y créditos del vector `JSONB`) o un **Asiento de Ajuste** referenciando el `parent_journal_entry_id` y el motivo obligatorio de auditoría.
2. **Bitácora Criptográfica / Estructurada (`audit_logs`)**:
   - Registra toda acción sobre tablas financieras, operativas y de configuración CRUD:
     - `company_id`, `user_id`, `role_snapshot`, `ip_address`, `user_agent`, `occurred_at`.
     - `table_name`, `record_id`, `action` (`INSERT`, `UPDATE`, `STATE_TRANSITION`, `REVERSAL`).
     - `previous_state JSONB`, `new_state JSONB`, `diff_summary JSONB`.
3. **Tablero del Auditor Contable (Controles Automáticos)**:
   - **Detector de Asientos Manuales en Cuentas de Control**: Lista y alerta cualquier asiento manual (no originado por el sub-módulo respectivo) que haya tocado cuentas de Bancos, Inventarios, CxC o CxP.
   - **Verificador de Continuidad de Correlativos**: Identifica saltos en la numeración de facturas, comprobantes de retención o asientos de diario.
   - **Auditor de Tasas de Cambio Atípicas**: Alerta transacciones cuya tasa de cambio aplicada se desvíe más de un porcentaje configurable respecto a la tasa oficial del día en `exchange_rates`.
   - **Navegación *Drill-Down* / *Drill-Around* Completa**: Desde cualquier cifra de un Estado Financiero -> al Libro Mayor -> al Asiento Contable -> al Documento Administrativo Origen (Factura, Recepción, Nómina, Pago) y sus archivos adjuntos.

---

## Macro-Tarea 10: Gestión de Plan de Cuentas Contable

### 10.1. Especificación Funcional y Técnica del Catálogo de Cuentas (`chart_of_accounts`)
* **Estructura Jerárquica recursiva (`parent_account_id`)**: Soporta niveles ilimitados definidos por la máscara de cada empresa en `companies` (ej. Clase -> Grupo -> Subgrupo -> Cuenta Mayor -> Subcuenta Auxiliar).
* **Atributos de Control por Cuenta**:
  - `account_code` y `account_name` (con soporte de traducción opcional para reportes internacionales).
  - `ifrs_element`: Clasificación contable fundamental (`ASSET`, `LIABILITY`, `EQUITY`, `REVENUE`, `COST`, `EXPENSE`, `MEMORANDUM`).
  - `financial_statement_section_id`: Vínculo a la tabla CRUD de rubros de presentación NIIF (ej. *Efectivo y Equivalentes*, *Propiedades, Planta y Equipo*, *Ingresos de Actividades Ordinarias*, *Gastos de Administración*) para armar los Estados Financieros sin quemar códigos en código.
  - `cash_flow_activity_type`: Clasificación para el Estado de Flujos de Efectivo NIC 7 (`OPERATING`, `INVESTING`, `FINANCING`, `CASH_EQUIVALENT`).
  - `nature`: `DEBIT` o `CREDIT`.
  - `allows_movement`: Booleano (solo las cuentas hoja `true` reciben líneas de asiento; las cuentas padre agregan dinámicamente los saldos de sus hijas).
  - `is_monetary_item`: Booleano que indica si el saldo de la cuenta representa unidades monetarias a recibir o pagar y debe reexpresarse al cierre según **NIC 21**.
  - `requires_third_party`, `requires_cost_center`, `requires_document_ref`: Validaciones que el motor de asientos exige antes de permitir guardar una línea en `journal_entry_lines`.

---

## Macro-Tarea 11: Gestión de Tablero de Indicadores (KPIs) y Constructor Dinámico para el Usuario

### 11.1. Catálogo de Indicadores Mínimos Requeridos (Precargados vía Semilla CRUD)
Todos los indicadores se calculan en tiempo real a partir de los saldos contables multimoneda en `JSONB`, permitiendo cambiar con un selector la moneda del tablero (`USD`, `EUR`, `VES`, etc.) y ver la evolución mensual comparativa:

| Categoría | Indicador (KPI) | Fórmula Contable Parametrizada (Basada en Rubros NIIF) |
| :--- | :--- | :--- |
| **Liquidez y Solvencia** | **1. Razón de Liquidez Corriente** | $\frac{\text{Activo Corriente}}{\text{Pasivo Corriente}}$ |
| **Liquidez y Solvencia** | **2. Prueba Ácida (Quick Ratio)** | $\frac{\text{Activo Corriente} - \text{Inventarios}}{\text{Pasivo Corriente}}$ |
| **Liquidez y Solvencia** | **3. Capital de Trabajo Neto** | $\text{Activo Corriente} - \text{Pasivo Corriente}$ |
| **Liquidez y Solvencia** | **4. Razón de Endeudamiento Total** | $\frac{\text{Pasivo Total}}{\text{Activo Total}} \times 100$ |
| **Rentabilidad** | **5. Margen Bruto de Utilidad (%)** | $\frac{\text{Ingresos Ordinarios} - \text{Costo de Ventas}}{\text{Ingresos Ordinarios}} \times 100$ |
| **Rentabilidad** | **6. EBITDA** | $\text{Utilidad Operativa (EBIT)} + \text{Depreciaciones} + \text{Amortizaciones}$ |
| **Rentabilidad** | **7. Margen Operativo y Margen Neto (%)** | $\frac{\text{Utilidad Neta del Período}}{\text{Ingresos Ordinarios}} \times 100$ |
| **Rentabilidad** | **8. ROE (Rentabilidad sobre Patrimonio) y ROA** | $\frac{\text{Utilidad Neta}}{\text{Patrimonio Promedio}} \times 100$ |
| **Eficiencia y Ciclo de Caja** | **9. Días Promedio de Cobro (DSO)** | $\frac{\text{Cuentas por Cobrar Comerciales}}{\text{Ventas a Crédito del Período}} \times \text{Días del Período}$ |
| **Eficiencia y Ciclo de Caja** | **10. Días Promedio de Pago a Proveedores (DPO)** | $\frac{\text{Cuentas por Pagar Comerciales}}{\text{Compras a Crédito / Costo de Ventas}} \times \text{Días del Período}$ |
| **Eficiencia y Ciclo de Caja** | **11. Rotación y Días de Inventario (DIO)** | $\frac{\text{Inventario Promedio}}{\text{Costo de Ventas}} \times \text{Días del Período}$ |
| **Eficiencia y Ciclo de Caja** | **12. Ciclo de Conversión de Efectivo (CCC)** | $\text{DIO} + \text{DSO} - \text{DPO}$ |

### 11.2. Constructor Visual de Nuevos Indicadores para el Usuario (*Custom KPI Builder*)
Para que el usuario cree nuevos indicadores con facilidad sin requerir programación:
1. **Selector de Variables Contables y Operativas**: El usuario arrastra o selecciona bloques en una interfaz minimalista:
   - `SALDO_RUBRO("ACTIVO_CORRIENTE")`, `SALDO_CUENTA("4.01.01")`, `MOVIMIENTO_DEBE(...)`, `MOVIMIENTO_HABER(...)`, `SALDO_CENTRO_COSTO("VENTAS")`, o valores del período anterior (`PERIODO_ANTERIOR(...)`).
2. **Operadores y Formato**: Permite combinar variables con `+`, `-`, `*`, `/`, `( )`, definir formato de salida (`Moneda`, `Porcentaje`, `Ratio Decimal`, `Días`) y configurar rangos de alerta visual (`Meta Óptima`, `Advertencia`, `Crítico`).
3. **Almacenamiento Seguro en `JSONB`**: La definición se guarda como un Árbol Sintáctico Abstracto (AST en `JSONB`) en la tabla `kpi_definitions`, evaluado en el servidor sobre las vistas agregadas de contabilidad.

---

## Macro-Tarea 12: Gestión Multimoneda con Relación Contable Exacta en Todos los Reportes

### 12.1. Cómo se Garantiza la Relación Contable Universal en Cualquier Moneda
El requerimiento establece que no se trata de una simple reexpresión visual aproximada al vuelo, sino de una **contabilidad multimoneda real** donde todos los reportes financieros (`Balance General`, `Estado de Resultados`, `Estado de Cambios en el Patrimonio`, `Flujo de Efectivo`, `Balance de Comprobación`, `Libro Diario` y `Libro Mayor`) cuadren entre sí al centavo en cada moneda configurada.

Esto se logra mediante **3 Reglas Matemáticas en el Motor Contable**:
1. **Cuadre por Asiento en el Vector `JSONB`**:
   - Cada asiento contable se guarda ya cuadrado en todas las monedas activas de la empresa (`USD`, `EUR`, `VES`, etc.). Si un asiento tiene 10 líneas, la suma de `debit` menos la suma de `credit` es exactamente `0.00` en `USD`, `0.00` en `EUR` y `0.00` en `VES`.
2. **Cancelación Histórica + Diferencial Cambiario Explícito**:
   - Cuando una partida abierta (como una factura por cobrar o por pagar) se liquida total o parcialmente, el descargo de la cuenta de activo/pasivo utiliza exactamente los importes del vector `JSONB` con que nació la factura, y cualquier variación por tasa del día se registra como una línea explícita de **Ganancia/Pérdida por Diferencia en Cambio** dentro del mismo asiento. Así, jamás quedan "residuos fantasmas" en una moneda cuando la factura ya está pagada en otra.
3. **Derivación Directa de Todos los Reportes desde el Vector `JSONB`**:
   - Dado que cada asiento individual cumple $\sum \text{Debe}_m = \sum \text{Haber}_m$ para toda moneda $m$, por propiedad lineal de la sumatoria:
     $$\sum_{i=1}^{N} \text{Debe}_{i,m} = \sum_{i=1}^{N} \text{Haber}_{i,m}$$
   - Esto garantiza matemáticamente que el Balance de Comprobación, el Mayor, el Estado de Resultados y el Balance General mantengan relación contable perfecta en el 100% de las monedas configuradas.

---

## Macro-Tarea 13: Estándares Contables Internacionales NIIF / NIC (IFRS / IAS)

### 13.1. Matriz de Normas Implementadas en el Motor del ERP

| Norma Internacional | Ámbito de Aplicación en el ERP | Implementación Técnica en el Sistema |
| :--- | :--- | :--- |
| **Marco Conceptual y NIC 1** | Presentación de Estados Financieros | Base de acumulación (devengo), negocio en marcha, no compensación de activos/pasivos salvo permiso expreso, y estructura configurable de los 4 Estados Financieros básicos + Notas. |
| **NIC 2** | Inventarios | Valuación al menor entre el Costo (Promedio Ponderado o PEPS multimoneda, incluyendo costos de internación) y el Valor Neto Realizable (VNR). |
| **NIC 7** | Estado de Flujos de Efectivo | Clasificación automática de flujos en Actividades de Operación, Inversión y Financiación, con separación del efecto de las variaciones en las tasas de cambio sobre el efectivo. |
| **NIC 8** | Políticas Contables, Estimaciones y Errores | Prohibición de edición destructiva de asientos cerrados; trazabilidad de ajustes retrospectivos y cambios prospectivos de vida útil en activos. |
| **NIC 12** | Impuesto a las Ganancias | Soporte para cuentas de impuesto corriente e impuesto diferido (diferencias temporarias entre base contable NIIF y base fiscal). |
| **NIC 16 y NIC 38** | Propiedades, Planta y Equipo / Intangibles | Depreciación por componentes, valor residual configurable, modelo del costo y modelo de revaluación (ORI). |
| **NIC 19** | Beneficios a los Empleados | Reconocimiento mensual devengado de beneficios a corto plazo (sueldos, vacaciones, bonos) y pasivos por beneficios post-empleo/terminación. |
| **NIC 21** | Efectos de las Variaciones en Tasas de Cambio | Moneda funcional, monedas de presentación múltiples en vector `JSONB`, registro inicial a tasa de fecha de transacción y valoración de partidas monetarias a tasa de cierre. |
| **NIC 36** | Deterioro del Valor de los Activos | Registro y reversión controlada de pérdidas por deterioro en activos fijos e intangibles. |
| **NIIF 15** | Ingresos de Contratos con Clientes | Reconocimiento de ingresos al satisfacer obligaciones de desempeño (entrega de bienes o avance de servicios) y manejo de pasivos por contratos (anticipos/ingresos diferidos). |

---

## Macro-Tarea 14: Arquitectura Altamente Configurable (Cero Datos en Código)

### 14.1. Reglas de Gobernanza para Desarrolladores y Agentes
1. **Prohibición de Constantes de Dominio en TypeScript/Svelte**:
   - Ningún archivo `.ts` o `.svelte` puede contener arreglos estáticos de monedas, porcentajes de IVA, listas de bancos, tipos de identificación fiscal o códigos de cuentas contables.
2. **Patrón *Metadata-Driven UI & Backend***:
   - Todo selector (`<Select>`), tabla de reglas o validador consume sus opciones desde el endpoint o `load` function asociado a su tabla maestra CRUD (`CRUD-01` a `CRUD-20`).
3. **Semillas Iniciales Editables (*Editable Database Seeds*)**:
   - Cuando se requiere un dato inicial para arrancar el sistema, este se inserta mediante el motor de semillas en la tabla maestra correspondiente y cuenta inmediatamente con su pantalla CRUD para que el administrador pueda editarlo, desactivarlo o ampliarlo sin tocar el código fuente.

---

## Macro-Tarea 15: Arquitectura Multi-Empresa (Multi-Tenant con Separación de Datos)

### 15.1. Aislamiento en Base de Datos y Aplicación
1. **Columna `company_id` + PostgreSQL Row-Level Security (RLS)**:
   - Todas las tablas maestras por empresa, operativas y contables incluyen `company_id UUID NOT NULL REFERENCES companies(id)`.
   - Políticas RLS activas en PostgreSQL aseguran que una sesión solo pueda leer o escribir filas cuyo `company_id` coincida con `current_setting('app.current_company_id', true)::uuid`.
2. **Cambio Rápido de Empresa (*Company Switcher*) y Consolidación**:
   - Un usuario autorizado en múltiples empresas del grupo puede cambiar de empresa activa desde la barra superior sin cerrar sesión, recargando instantáneamente las monedas, plan de cuentas y permisos RBAC de esa entidad.

---

## Macro-Tarea 16: Registro de Asientos Contables Multimoneda en `JSONB` de PostgreSQL

### 16.1. Especificación Técnica del Esquema y Validación PL/pgSQL en PostgreSQL
Cada línea de asiento (`journal_entry_lines`) almacena la columna `currency_amounts JSONB NOT NULL` (indexada con `GIN` usando `jsonb_path_ops`) con la siguiente estructura tipada:

```json
{
  "USD": { "debit": "1500.0000", "credit": "0.0000", "rate": "1.00000000" },
  "EUR": { "debit": "1380.0000", "credit": "0.0000", "rate": "0.92000000" },
  "VES": { "debit": "67500.0000", "credit": "0.0000", "rate": "45.00000000" }
}
```

Las monedas obligatorias del vector por cada entidad se leen dinámicamente de `company_currencies` (`CRUD-07`, tabla aislada por `company_id` con PostgreSQL RLS activo).

#### Función y Trigger Diferido de Integridad de Partida Doble Multimoneda en PostgreSQL:
```sql
/**
 * POR QUÉ SE USA ESTA FUNCIÓN:
 * Garantiza a nivel del motor PostgreSQL (ACID) que ningún asiento contable pueda
 * pasar a estado 'POSTED' si omite alguna moneda activa de la empresa o presenta un
 * descuadre (Debe != Haber) en cualquiera de las monedas configuradas en company_currencies.
 */
CREATE OR REPLACE FUNCTION fn_validate_multicurrency_journal_balance()
RETURNS TRIGGER AS $$
DECLARE
    v_currency_code TEXT;
    v_line_count INTEGER;
    v_missing_lines INTEGER;
    v_total_debit NUMERIC(28, 4);
    v_total_credit NUMERIC(28, 4);
BEGIN
    IF NEW.status = 'POSTED' THEN
        SELECT COUNT(*) INTO v_line_count
        FROM journal_entry_lines
        WHERE journal_entry_id = NEW.id
          AND company_id = NEW.company_id;

        IF v_line_count = 0 THEN
            RAISE EXCEPTION 'Asiento inválido (%): No contiene líneas contables para contabilizar.', NEW.entry_number;
        END IF;

        -- Itera sobre cada moneda activa configurada para la empresa en CRUD-07 (company_currencies)
        FOR v_currency_code IN
            SELECT currency_code FROM company_currencies
            WHERE company_id = NEW.company_id AND is_active = true
        LOOP
            SELECT
                COUNT(*) FILTER (WHERE NOT (currency_amounts ? v_currency_code)),
                COALESCE(SUM(((currency_amounts -> v_currency_code ->> 'debit')::NUMERIC(28,4))), 0),
                COALESCE(SUM(((currency_amounts -> v_currency_code ->> 'credit')::NUMERIC(28,4))), 0)
            INTO v_missing_lines, v_total_debit, v_total_credit
            FROM journal_entry_lines
            WHERE journal_entry_id = NEW.id
              AND company_id = NEW.company_id;

            IF v_missing_lines > 0 THEN
                RAISE EXCEPTION 'Asiento inválido (%): Existen % líneas sin la moneda activa % en currency_amounts.',
                    NEW.entry_number, v_missing_lines, v_currency_code;
            END IF;

            IF v_total_debit <= 0 AND v_total_credit <= 0 THEN
                RAISE EXCEPTION 'Asiento inválido (%): Total en cero para la moneda activa %.', NEW.entry_number, v_currency_code;
            END IF;

            IF v_total_debit <> v_total_credit THEN
                RAISE EXCEPTION 'Descuadre contable en asiento (%) para la moneda %: Total Debe (%) != Total Haber (%).',
                    NEW.entry_number, v_currency_code, v_total_debit, v_total_credit;
            END IF;
        END LOOP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

/**
 * POR QUÉ SE USA UN CONSTRAINT TRIGGER DIFERIDO:
 * Permite insertar la cabecera en journal_entries y sus líneas en journal_entry_lines
 * dentro de la misma transacción ACID antes de ejecutar la validación final en el COMMIT.
 * Se complementa con un trigger BEFORE INSERT/UPDATE/DELETE en journal_entry_lines que
 * impide alterar líneas cuando el asiento padre ya se encuentra en estado 'POSTED' (NIC 8).
 */
CREATE CONSTRAINT TRIGGER trg_validate_multicurrency_journal_balance
AFTER INSERT OR UPDATE OF status ON journal_entries
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW
EXECUTE FUNCTION fn_validate_multicurrency_journal_balance();
```
