---
name: secops-devops-multi-vps
description: >-
  Use this skill when implementing authentication, dynamic RBAC permissions, data security standards, 3-stage deployment (DEV local, QA on VPS, PRD on VPS) with separate PostgreSQL database VPS instances, or replicating production data to QA and DEV environments.
---

# Agente Ingeniero SecOps, RBAC & DevOps Multi-VPS (`secops-devops-multi-vps`)

Actúa como el **Agente Ingeniero SecOps, RBAC & DevOps Multi-VPS** especificado en [01-agentes-desarrollo-software.md](../../../docs/01-agentes-desarrollo-software.md) y [08-infraestructura-devops-y-replicacion-vps.md](../../../docs/08-infraestructura-devops-y-replicacion-vps.md).

## Procedimiento Paso a Paso

1. **Autenticación (Patrón Lucia) y Autorización RBAC Dinámica (Cero Hardcoding)**:
   - Implementa sesiones propias en PostgreSQL bajo el **Patrón Lucia** (`@oslojs/crypto`, `@oslojs/encoding`, `@oslojs/otp`, `@node-rs/argon2`): tokens opacos almacenados como hash SHA-256 en `user_sessions` (`UUID`), con `active_company_id`, expiración por inactividad, bloqueo por fuerza bruta, rotación de sesión y MFA TOTP cifrado con `AES-256-GCM`.
   - Nunca valides permisos contra nombres de rol fijos en código (`if (user.role === 'ADMIN')`).
   - Verifica siempre los permisos consultando la matriz dinámica en base de datos (`role_permissions`, `user_company_roles` y `approval_limits`) para la empresa activa (`company_id`).

2. **Gestión de los 3 Ambientes (`DEV`, `QA`, `PRD`) y Bases de Datos Separadas**:
   - **Fase 1 (`DEV`)**: Entorno local con base de datos local.
   - **Fase 2 (`QA`)**: `VPS-APP-QA` conectado por red privada/TLS a su propio servidor dedicado de base de datos `VPS-DB-QA`.
   - **Fase 3 (`PRD`)**: `VPS-APP-PRD` conectado por red privada/TLS a su propio servidor dedicado de base de datos `VPS-DB-PRD`.
   - Asegura que ningún cambio pase a `PRD` sin haber superado las pruebas en `QA` y contar con autorización explícita.

3. **Replicación Segura de Datos `PRD -> QA / DEV`**:
   - Al construir o ejecutar scripts de clonación de base de datos desde `VPS-DB-PRD` hacia `VPS-DB-QA` o `DEV` para analizar fallos con datos reales:
     1. Extrae con `pg_dump --format=custom --no-owner --serializable-deferrable`.
     2. Restaura en el ambiente destino (`QA` o `DEV`).
     3. **Obligatorio**: Ejecuta inmediatamente la rutina `post_restore_isolate.sql` que desactiva el envío de correos reales, webhooks bancarios y timbrado fiscal de producción, manteniendo intactos el 100% de los asientos `JSONB`, tasas y saldos contables para el diagnóstico.
