# 07. Arquitectura Técnica: Svelte 5 (Runes), SvelteKit, PostgreSQL, UX/UI Minimalista y Seguridad RBAC

## 1. Stack Tecnológico y Principios de Arquitectura

El ERP se construye sobre un stack moderno de alto rendimiento, tipado de extremo a extremo y modularidad estricta:

| Capa | Tecnología | Versión / Estándar | Propósito Técnico |
| :--- | :--- | :--- | :--- |
| **Framework UI** | **Svelte 5** | Runes (`$state`, `$derived`, `$effect`, `$props`, `$snippets`) | Reactividad fina compilada sin Virtual DOM, ideal para grillas contables densas. |
| **Meta-Framework** | **SvelteKit** | Última versión estable (`@sveltejs/kit` v2+) | SSR, Server Loaders, Form Actions progresivas, Hooks de seguridad y API endpoints. |
| **Sistema UX/UI** | **Tailwind CSS v4 + shadcn-svelte (Bits UI)** | Diseño Minimalista Desktop & Móvil | Interfaz limpia, consistente, accesible por teclado y adaptable a pantallas táctiles. |
| **Empaquetado Móvil** | **PWA Instalable + Capacitor** | Web + iOS / Android | Un único código base SvelteKit que opera en navegador de computador y como app móvil. |
| **Base de Datos** | **PostgreSQL** | v16 / v17 Autogestionado | Transaccionalidad ACID, Row-Level Security (RLS) multi-empresa y motor `JSONB` indexado. |
| **Capa de Datos** | **Drizzle ORM + postgres.js** | SQL-like Type-Safe | Consultas tipadas sin sobrecarga, migraciones deterministas y soporte nativo `JSONB`. |
| **Aritmética Contable** | **Decimal.js** | Precisión arbitraria (28 dígitos) | Cero errores de punto flotante (IEEE 754) en conversiones cambiarias y prorrateos. |
| **Autenticación / RBAC** | **Lucia Pattern / Better-Auth + RBAC en BD** | Sesiones HttpOnly + MFA TOTP | Control granular de acceso por empresa, sucursal, módulo, acción y límite monetario. |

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
│   ├── states/                            # Clases reactivas Svelte 5 (.svelte.ts) fuera del HTML
│   │   ├── journal-entry.svelte.ts        # Estado reactivo y validación en vivo Debe=Haber multimoneda
│   │   ├── batch-payment.svelte.ts        # Selección masiva de facturas y cálculo de diferencial en vivo
│   │   └── kpi-builder.svelte.ts          # Estado del editor de fórmulas de indicadores
│   └── server/
│       ├── db/
│       │   ├── index.ts                   # Wrapper withTenantTransaction(companyId, userId, callback)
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

## 4. Sistema UX/UI Minimalista y Adaptativo (Computador y Móvil)

### 4.1. Principios de Diseño Visual y Ergonomía
1. **Minimalismo Funcional y Cero Ruido Visual**:
   - Paleta neutra de alto contraste (modo claro de alto confort para oficinas iluminadas y modo oscuro `Slate` para sesiones prolongadas de auditoría), acentos semánticos sobrios (esmeralda para cuadre contable, ámbar para borradores/advertencias, carmesí para descuadres o vencimientos).
2. **Tipografía Financiera Estricta**:
   - Fuente *Sans-Serif* limpia (`Inter` / `Geist`) para textos e interfaz, y fuente *Monospace* con `font-variant-numeric: tabular-nums` (`JetBrains Mono` / `Geist Mono`) obligatoria para todos los montos, tasas de cambio, fechas, códigos de cuenta y correlativos, garantizando que los puntos decimales queden perfectamente alineados verticalmente.
3. **Selector Global Persistente en la Barra Superior**:
   - **Empresa Activa** (Multi-tenant switcher).
   - **Período Contable de Trabajo**.
   - **Moneda de Visualización Activa**: Permite conmutar en cualquier pantalla o reporte entre cualquiera de las monedas configuradas por la empresa sin recargar la página, leyendo la clave correspondiente del vector `JSONB`.
4. **Adaptación Automática Computador vs. Móvil**:
   - **Vista Desktop (`>= 1024px`)**: Menú lateral colapsable, paleta de comandos rápida (`Ctrl+K`), grillas editables en línea con navegación por flechas y `Tab`, paneles divididos (*Split View*) para ver el asiento contable al lado del documento PDF/origen.
   - **Vista Móvil (`< 768px` - PWA / Capacitor)**:
     - Barra de navegación inferior fija con los 5 accesos más frecuentes según el rol del usuario.
     - Transformación automática de tablas anchas en **Tarjetas Financieras Compactas** con gesto de deslizamiento para aprobar, ver asiento o descargar comprobante.
     - Uso de cámara nativa para escaneo de códigos de barras/QR en toma física de inventario y adjunto fotográfico de soportes contables.

---

## 5. Seguridad de Datos, Autenticación y RBAC Granular

1. **Wrapper de Transacción con Aislamiento RLS Automático**:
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
2. **Seguridad de Datos en Tránsito y en Reposo**:
   - Cifrado TLS 1.3 en todas las comunicaciones cliente-servidor y entre el VPS de Aplicación y el VPS de Base de Datos PostgreSQL.
   - Cifrado con clave de entorno (`AES-256-GCM`) para secretos almacenados en tablas de integración (tokens bancarios, certificados de firma electrónica).
   - Protección nativa en SvelteKit contra CSRF, cabeceras estrictas `Content-Security-Policy (CSP)`, `Strict-Transport-Security (HSTS)` y limitación de tasa (*Rate Limiting*) en rutas de autenticación y exportación masiva.
