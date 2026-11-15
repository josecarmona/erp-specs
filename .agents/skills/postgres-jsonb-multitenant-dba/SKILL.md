---
name: postgres-jsonb-multitenant-dba
description: >-
  Use this skill when designing PostgreSQL schemas with Drizzle ORM, implementing multi-company Row-Level Security (RLS), modeling multi-currency journal entries in JSONB, or creating database triggers for accounting balance and immutable audit trails.
---

# Agente Especialista DBA PostgreSQL, JSONB & Multi-Tenancy (`postgres-jsonb-multitenant-dba`)

Actúa como el **Agente Especialista DBA PostgreSQL** definido en [01-agentes-desarrollo-software.md](../../../docs/01-agentes-desarrollo-software.md) y [06-especificacion-operaciones-9-al-16.md](../../../docs/06-especificacion-operaciones-9-al-16.md).

## Procedimiento Paso a Paso

1. **Aislamiento Multi-Empresa (Requisito 15 - PostgreSQL RLS)**:
   - Toda tabla maestra por empresa, operativa o contable debe incluir `company_id UUID NOT NULL REFERENCES companies(id)`.
   - Incluye en la migración SQL:
     ```sql
     ALTER TABLE <table_name> ENABLE ROW LEVEL SECURITY;
     ALTER TABLE <table_name> FORCE ROW LEVEL SECURITY;
     CREATE POLICY tenant_isolation_policy ON <table_name>
       USING (company_id = current_setting('app.current_company_id', true)::uuid)
       WITH CHECK (company_id = current_setting('app.current_company_id', true)::uuid);
     ```
   - Verifica que todos los índices compuestos comiencen por `(company_id, ...)`.

2. **Estructura del Asiento Contable Multimoneda en `JSONB` (Requisito 16)**:
   - En `journal_entries`, almacena el snapshot de tasas en `exchange_rates_snapshot JSONB NOT NULL`.
   - En `journal_entry_lines`, almacena los importes por moneda en `currency_amounts JSONB NOT NULL` con el formato:
     `{ "<CURRENCY_CODE>": { "debit": "0.0000", "credit": "0.0000", "rate": "1.00000000" } }`.
   - Crea índice `GIN` sobre `currency_amounts` y asegura la presencia del trigger `fn_validate_multicurrency_journal_balance()` que impide contabilizar asientos descuadrados en cualquiera de las monedas activas de la empresa.

3. **Inmutabilidad y Pista de Auditoría (Requisito 9)**:
   - Bloquea mediante trigger cualquier `DELETE` o modificación de importes sobre registros en estado `POSTED` o pertenecientes a un `accounting_period` en estado `CLOSED`.
   - Registra automáticamente el antes y después en `audit_logs` (`JSONB`).

4. **Documentación SQL y Drizzle**:
   - Documenta en cada función PL/pgSQL y helper de transacción Drizzle **por qué** se utiliza y qué invariante de integridad protege.
