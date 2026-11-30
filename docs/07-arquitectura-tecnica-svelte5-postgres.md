# 07. Arquitectura Técnica: Svelte 5 (Runes), SvelteKit, PostgreSQL, UX/UI Minimalista y Seguridad RBAC

## 1. Stack Tecnológico y Principios de Arquitectura

El ERP se construye sobre un stack moderno de alto rendimiento, tipado de extremo a extremo y modularidad estricta:

| Capa | Tecnología | Versión / Estándar | Propósito Técnico |
| :--- | :--- | :--- | :--- |
| **Framework UI** | **Svelte 5** | Runes (`$state`, `$derived`, `$effect`, `$props`) y `{#snippet}` / `{@render}` | Reactividad fina compilada sin Virtual DOM, ideal para grillas contables densas. |
| **Meta-Framework** | **SvelteKit** | Última versión estable (`@sveltejs/kit` v2+) | SSR, Server Loaders, Form Actions progresivas, Hooks de seguridad y API endpoints. |
| **Sistema UX/UI** | **Tailwind CSS v4 + shadcn-svelte (Bits UI)** | Diseño *Mobile-First Extremo* -> Desktop | Pensado primero para operación con una mano en smartphones y ampliado progresivamente a escritorio. |
| **Empaquetado y APIs Móviles** | **Web APIs + PWA Instalable + Capacitor** | `src/lib/device/` + Web + iOS / Android | Aplicación web única con acceso progresivo a cámara/QR, biometría `WebAuthn`, GPS, `Web Share`, háptica y offline. |
| **Base de Datos** | **PostgreSQL** | v16 / v17 Autogestionado | Transaccionalidad ACID, Row-Level Security (RLS) multi-empresa y motor `JSONB` indexado. |
| **Capa de Datos** | **Drizzle ORM + postgres.js** | SQL-like Type-Safe | Consultas tipadas sin sobrecarga, migraciones deterministas y soporte nativo `JSONB`. |
| **Aritmética Contable** | **Decimal.js** | Precisión arbitraria (28 dígitos) | Cero errores de punto flotante (IEEE 754) en conversiones cambiarias y prorrateos. |
| **Autenticación / RBAC** | **Patrón Lucia (`@oslojs/*` + Argon2id) + RBAC en BD** | Sesiones HttpOnly en `user_sessions` + MFA TOTP | Tokens opacos (hash SHA-256), `active_company_id` en UUID y control granular por empresa, sucursal, acción y límite monetario. |

---

## 2. Arquitectura Modular en SvelteKit y Límite de `< 750 Líneas`

Para cumplir estrictamente el requerimiento de que **ningún archivo `.svelte` ni sección HTML supere las 750 líneas**, el proyecto aplica una arquitectura de **Descomposición en 4 Capas por Dominio**:

```text
src/
├── hooks.server.ts                        # Autenticación, resolución de company_id (RLS) y guardia RBAC
├── lib/
│   ├── components/
│   │   ├── ui/                            # Primitivos minimalistas shadcn-svelte (Button, Input, Table, Sheet)
│   │   ├── erp-shell/                     # Navegación Desktop (Sidebar/Command Palette) y Móvil (Bottom Bar)
│   │   ├── crud-engine/                   # Motor genérico reutilizable para los 20 Maestros CRUD (<350 líneas c/u)
│   │   └── modules/                       # Sub-componentes específicos de dominio (<400 líneas c/u)
│   │       ├── accounting/                # Grilla de asiento multimoneda, árbol de plan de cuentas, visor JSONB
│   │       ├── sales/                     # Cabecera de factura, selector de lotes/precios, modal de cobro
│   │       ├── purchases/                 # Orden de compra, comparador 3-Way Match, costos de internación
│   │       ├── inventory/                 # Visor Kardex multimoneda, conteo físico móvil
│   │       ├── fixed-assets/              # Ficha de componentes NIC 16, simulador de depreciación
│   │       ├── payroll/                   # Constructor visual de fórmulas de nómina, recibo interactivo
│   │       ├── treasury/                  # Lote de pago masivo, conciliador bancario
│   │       └── kpi-dashboard/             # Tarjetas de indicadores y constructor de fórmulas del usuario
│   ├── device/                            # Capa adaptativa del smartphone (Cámara/QR, WebAuthn, GPS, Share, Háptica, Offline)
│   ├── states/                            # Clases reactivas Svelte 5 (.svelte.ts) fuera del HTML
│   │   ├── journal-entry.svelte.ts        # Estado reactivo y validación en vivo Debe=Haber multimoneda
│   │   ├── batch-payment.svelte.ts        # Selección masiva de facturas y cálculo de diferencial en vivo
│   │   └── kpi-builder.svelte.ts          # Estado del editor de fórmulas de indicadores
│   └── server/
│       ├── auth/                          # Patrón Lucia (@oslojs/* + Argon2id), sesiones SHA-256 y TOTP MFA
│       ├── db/
│       │   ├── index.ts                   # Wrapper withCompanyContext(companyId, userId, operation)
│       │   └── schema/                    # Esquemas Drizzle separados por módulo (01-core, 02-accounting, etc.)
│       └── services/                      # Lógica contable y administrativa pura con JSDoc obligatorio
└── routes/
    ├── (auth)/                            # Login, MFA, Selección de Empresa
    └── (app)/                             # Rutas protegidas (<250 líneas por +page.svelte, componiendo sub-vistas)
```

### 2.1. Estrategia Práctica para no Superar Jamás las 750 Líneas
1. **Páginas Orquestadoras Delgadas (`+page.svelte` <= 250 líneas)**:
   - Un archivo `+page.svelte` solo coordina el layout de la vista, recibe `let { data, form } = $props()` e instancia los sub-componentes del módulo (`<InvoiceHeader />`, `<InvoiceLinesGrid />`, `<MulticurrencyTotalsFooter />`).
2. **Extracción de Estado a Módulos `.svelte.ts`**:
   - Toda la lógica de cálculo en cliente, validaciones de líneas, filtros y manejo de teclado vive en clases `.svelte.ts` que usan `$state` y `$derived`, manteniendo el archivo `.svelte` limpio y enfocado en la presentación.
3. **Motor Único de Maestros CRUD (`<MasterCrudView />`)**:
   - En lugar de duplicar código HTML para los 20 maestros CRUD (Monedas, Bancos, Impuestos, Centros de Costo, Categorías, etc.), se utiliza un componente declarativo `<MasterCrudView schema={...} />` que renderiza tabla, búsqueda, paginación, formulario modal/drawer y exportación de forma uniforme.

---

## 3. Estándar Obligatorio de Documentación en Código (El *Porqué* de cada Función)

Cada función escrita por los agentes de desarrollo o desarrolladores humanos debe incluir un comentario estructurado que responda explícitamente **POR QUÉ existe la función**, **QUÉ norma contable o regla operativa garantiza** y **CÓMO maneja errores o bordes multimoneda**:

```typescript
/**
 * @function buildMulticurrencyVector
 *
 * POR QUÉ SE USA ESTA FUNCIÓN:
 * En una contabilidad multimoneda real (Requisito 12 y 16 bajo NIC 21), cada línea de un
 * asiento contable debe quedar registrada simultáneamente en todas las monedas activas de
 * la empresa para que los reportes financieros cuadren sin diferencias de conversión al vuelo.
 *
 * QUÉ PROBLEMA RESUELVE:
 * Convierte un monto transaccional origen a cada una de las monedas configuradas en el
 * maestro `company_currencies`, utilizando aritmética exacta `Decimal.js` y respetando la
 * cantidad de decimales y el método de redondeo parametrizado en base de datos para cada moneda.
 *
 * @param amount - Importe en la moneda de la transacción original.
 * @param side - Naturaleza del movimiento en la línea ('debit' | 'credit').
 * @param transactionCurrency - Código de la moneda origen (ej. de tabla `currencies`).
 * @param ratesSnapshot - Mapa de tasas vigentes obtenidas del maestro `exchange_rates`.
 * @returns Vector JSONB listo para persistir en `journal_entry_lines.currency_amounts`.
 */
export function buildMulticurrencyVector(
	amount: Decimal,
	side: 'debit' | 'credit',
	transactionCurrency: string,
	ratesSnapshot: Record<string, { rate: string; decimals: number; roundingMode: Decimal.Rounding }>
): Record<string, { debit: string; credit: string; rate: string }> {
	const vector: Record<string, { debit: string; credit: string; rate: string }> = {};

	for (const [currencyCode, config] of Object.entries(ratesSnapshot)) {
		const rate = new Decimal(config.rate);
		const converted = amount
			.mul(rate)
			.toDecimalPlaces(config.decimals, config.roundingMode)
			.toFixed(config.decimals);

		const zero = new Decimal(0).toFixed(config.decimals);

		vector[currencyCode] = {
			debit: side === 'debit' ? converted : zero,
			credit: side === 'credit' ? converted : zero,
			rate: rate.toFixed(8)
		};
	}

	return vector;
}
```

---

## 4. Sistema UX/UI Minimalista, *Mobile-First Extremo* y Capacidades del Smartphone

### 4.1. Principios de Diseño Visual y Ergonomía
1. **Minimalismo Funcional y Cero Ruido Visual**:
   - Paleta neutra de alto contraste (modo claro de alto confort para exteriores/oficinas y modo oscuro `Slate` para sesiones prolongadas), acentos semánticos sobrios (esmeralda para cuadre contable, ámbar para borradores/advertencias, carmesí para descuadres o vencimientos).
2. **Tipografía Financiera Estricta**:
   - Fuente *Sans-Serif* limpia (`Inter` / `Geist`) para textos e interfaz, y fuente *Monospace* con `font-variant-numeric: tabular-nums` (`JetBrains Mono` / `Geist Mono`) obligatoria para todos los montos, tasas de cambio, fechas, códigos de cuenta y correlativos, garantizando que los puntos decimales queden perfectamente alineados verticalmente.
3. **Selector Global Persistente**:
   - **Empresa Activa** (Multi-tenant switcher).
   - **Período Contable de Trabajo**.
   - **Moneda de Visualización Activa**: Permite conmutar en cualquier pantalla o reporte entre cualquiera de las monedas configuradas por la empresa sin recargar la página, leyendo la clave correspondiente del vector `JSONB`.
4. **Prioridad *Mobile-First Extremo* (`< 768px`) y Progresión a Escritorio (`>= 1024px`)**:
   - **Uso Extremo en Teléfonos Móviles (Diseño Primario — PWA / Capacitor)**:
     - **Operación con una sola mano (*Thumb Zone*)**: Barra de navegación inferior fija con los accesos clave, acciones primarias en barra inferior pegajosa (`Sticky Action Bar`) y edición en *Bottom Sheets* en lugar de modales centrados pequeños.
     - **Ergonomía de viewport y teclado virtual**: Uso obligatorio de `100dvh`, `viewport-fit=cover` con `env(safe-area-inset-*)`, áreas táctiles `>= 44x44px`, inputs `>= 16px` en móvil para evitar auto-zoom de iOS/Android, y atributos semánticos (`inputmode="decimal"`, `numeric`, `email`, `autocomplete`).
     - **Cero scroll horizontal**: Toda tabla o listado colapsa de origen en **Tarjetas Financieras Compactas y Expandibles** con gestos rápidos para aprobar, inspeccionar el asiento o compartir comprobante.
   - **Adaptabilidad a Herramientas del Teléfono (`src/lib/device/`)**:
     - Detección progresiva (Web APIs estándar / PWA primero, potenciadas con plugins Capacitor si corre empaquetada):
       1. **Cámara y Escáner QR/Barras** (`getUserMedia`, `BarcodeDetector`, `<input capture="environment">`): conteos físicos de inventario, verificación de etiquetas QR de activos fijos y fotografía de facturas/soportes con compresión en cliente.
       2. **Biometría del Teléfono** (`WebAuthn` / biometría nativa): confirmación rápida (Face ID / Huella) sobre una sesión vigente del Patrón Lucia al aprobar lotes de pago o cierres.
       3. **Geolocalización** (`Geolocation API`): registro opcional de coordenadas en entregas/despachos (`DELIVERY_NOTE`) o auditoría de campo.
       4. **`Web Share API`, Portapapeles y Háptica**: compartir comprobantes PDF/retenciones a WhatsApp o correo del teléfono en un toque y vibración sutil (`navigator.vibrate`) en escaneos o errores de cuadre.
       5. **Resiliencia Offline (PWA Service Worker + `IndexedDB`)**: caché de catálogos y cola local idempotente para conteos físicos o borradores en zonas sin señal, sincronizando hacia PostgreSQL (donde siempre ocurren `RLS`, `RBAC` y cuadre `JSONB`).
   - **Vista Desktop (`>= 1024px` — Mejora Progresiva)**:
     - Menú lateral colapsable, paleta de comandos rápida (`Ctrl+K`), grillas editables en línea con navegación por flechas y `Tab`, y paneles divididos (*Split View*) para ver el asiento contable junto al documento PDF/origen.

---

## 5. Seguridad de Datos, Autenticación y RBAC Granular

1. **Autenticación bajo Patrón Lucia (`src/lib/server/auth/`)**:
   - **Tokens Opacos y Almacenamiento Seguro**: Al iniciar sesión, se genera un token aleatorio de alta entropía (`@oslojs/crypto/random` + `@oslojs/encoding`), se entrega al cliente en una cookie `HttpOnly; SameSite=Lax; Path=/` (con `Secure` obligatorio en `QA`/`PRD`) y se almacena únicamente su resumen **SHA-256** (`@oslojs/crypto/sha2`) como clave primaria/única en la tabla PostgreSQL `user_sessions`.
   - **Esquema de Sesión Multi-Empresa**: `user_sessions` guarda `id` (hash SHA-256), `user_id` (`UUID`), `active_company_id` (`UUID`), `active_branch_id` (`UUID`), `mfa_verified_at`, `last_activity_at` y `expires_at`. Al ejecutar `TRUNCATE TABLE user_sessions` en replicaciones `PRD -> QA/DEV` ([08-infraestructura-devops-y-replicacion-vps.md](./08-infraestructura-devops-y-replicacion-vps.md)), toda sesión de producción queda invalidada automáticamente.
   - **Criptografía y MFA**: Contraseñas derivadas con **Argon2id** (`@node-rs/argon2`) y verificación de segundo factor **TOTP** (`@oslojs/otp`) cuyo secreto se persiste cifrado en reposo mediante `AES-256-GCM`.
   - **Ciclo de Vida en `hooks.server.ts`**:
     - Valida la sesión contra PostgreSQL aplicando expiración absoluta, expiración por inactividad y renovación deslizante (*sliding window*) con parámetros configurables en base de datos.
     - Ejecuta rotación del token de sesión al autenticarse, verificar MFA o cambiar de empresa activa (*Company Switcher*), y bloquea temporalmente cuentas ante intentos fallidos consecutivos (fuerza bruta), registrando el evento en `audit_logs`.
     - Resuelve `event.locals.user`, `event.locals.session` y `event.locals.companyId` para inyectarlos en `withCompanyContext` y validar permisos dinámicos en `CRUD-04` (`role_permissions`, `user_company_roles`, `approval_limits`).

   ```typescript
   /**
    * POR QUÉ SE USA ESTA FUNCIÓN:
    * Valida la cookie opaca del usuario bajo el Patrón Lucia sin exponer secretos en JWT,
    * verifica vigencia absoluta y por inactividad configurada en base de datos, y entrega
    * el contexto (`userId`, `companyId`) necesario para activar PostgreSQL RLS y RBAC.
    */
   export async function validateSessionToken(
       rawToken: string
   ): Promise<{ session: UserSession | null; user: AuthUser | null }> {
       const sessionId = encodeHexLowerCase(sha256(new TextEncoder().encode(rawToken)));
       // Consulta en user_sessions + users verificando expires_at y last_activity_at
       // Renueva ventana deslizante si corresponde y retorna { session, user }
       return await lookupAndRefreshSession(sessionId);
   }
   ```

2. **Wrapper de Transacción con Aislamiento RLS Automático**:
   ```typescript
   /**
    * POR QUÉ SE USA ESTA FUNCIÓN:
    * Asegura que ninguna operación de base de datos se ejecute sin antes fijar en la
    * conexión PostgreSQL la empresa activa (`app.current_company_id`) y el usuario actual
    * (`app.current_user_id`), activando las políticas de Row-Level Security (RLS) y
    * alimentando los triggers automáticos de auditoría contable.
    */
   export async function withCompanyContext<T>(
       companyId: string,
       userId: string,
       operation: (tx: DrizzleTransaction) => Promise<T>
   ): Promise<T> {
       return await db.transaction(async (tx) => {
           await tx.execute(sql`SELECT set_config('app.current_company_id', ${companyId}, true)`);
           await tx.execute(sql`SELECT set_config('app.current_user_id', ${userId}, true)`);
           return await operation(tx);
       });
   }
   ```
3. **Seguridad de Datos en Tránsito y en Reposo**:
   - Cifrado TLS 1.3 en todas las comunicaciones cliente-servidor y entre el VPS de Aplicación y el VPS de Base de Datos PostgreSQL.
   - Cifrado con clave de entorno (`AES-256-GCM`) para secretos almacenados en tablas de integración (tokens bancarios, certificados de firma electrónica y secretos TOTP).
   - Protección nativa en SvelteKit contra CSRF, cabeceras estrictas `Content-Security-Policy (CSP)`, `Strict-Transport-Security (HSTS)` y limitación de tasa (*Rate Limiting*) en rutas de autenticación y exportación masiva.
