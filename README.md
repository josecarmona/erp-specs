# Ecosistema de Agentes IA y Especificación Integral del ERP Multimoneda NIIF

Bienvenido al repositorio maestro de especificaciones contextuales, técnicas, contables y operativas del **Sistema ERP Web y Móvil Multimoneda y Multi-Empresa**, junto con la definición ejecutable de sus **Agentes Especialistas de Inteligencia Artificial** para **Google Antigravity**.

---

## 1. Estructura del Proyecto

```text
C:/Users/carmo/projects/erp-specs/
├── README.md                                              # Índice maestro del proyecto
├── AGENTS.md                                              # Reglas globales siempre activas para Antigravity
├── docs/                                                  # Suite Documental Completa en Profundidad
│   ├── 01-agentes-desarrollo-software.md                  # Especificación de los 4 Agentes de Ingeniería de Software
│   ├── 02-agentes-normativas-contables.md                 # Especificación de los 5 Agentes Contables NIIF/NIC
│   ├── 03-protocolo-orquestacion-agentes.md               # Protocolo de Co-Diseño y Compuertas de Calidad (QG-1 a QG-5)
│   ├── 04-matriz-maestra-operaciones-y-crud.md            # Interrelación de los 16 módulos y los 20 Maestros CRUD (Cero Hardcoding)
│   ├── 05-especificacion-operaciones-1-al-8.md            # Ventas, Compras, Inventarios, Activos Fijos, Nómina, Cierres, Tesorería y Pagos
│   ├── 06-especificacion-operaciones-9-al-16.md           # Auditoría, Plan de Cuentas, KPIs, Multimoneda, NIIF, Multi-Empresa y JSONB
│   ├── 07-arquitectura-tecnica-svelte5-postgres.md        # Svelte 5 Runes, SvelteKit, Modularidad <750 líneas, JSDoc y RBAC
│   └── 08-infraestructura-devops-y-replicacion-vps.md     # Ambientes DEV/QA/PRD, VPS de BD separados y Replicación PRD -> QA/DEV
└── .agents/
    └── skills/                                            # Habilidades ejecutables de Antigravity (Progressive Disclosure)
        ├── svelte5-erp-architect/SKILL.md
        ├── postgres-jsonb-multitenant-dba/SKILL.md
        ├── ux-ui-minimalist-erp/SKILL.md
        ├── secops-devops-multi-vps/SKILL.md
        ├── ifrs-accounting-engine/SKILL.md
        ├── multicurrency-ias21-treasury/SKILL.md
        ├── parametric-payroll-tax-engine/SKILL.md
        └── audit-closing-kpi-controller/SKILL.md
```

---

## 2. Cobertura de las 16 Macro-Tareas del ERP

| # | Macro-Tarea Requerida | Documento de Especificación | Habilidad (`.agents/skills/`) Asociada |
| :-: | :--- | :--- | :--- |
| **1** | Ventas de bienes y servicios | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `ifrs-accounting-engine` |
| **2** | Compras de bienes y servicios | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `ifrs-accounting-engine` |
| **3** | Gestión de inventarios | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `ifrs-accounting-engine` |
| **4** | Gestión de activos fijos | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `ifrs-accounting-engine` |
| **5** | Nómina de personal con asignaciones y deducciones | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `parametric-payroll-tax-engine` |
| **6** | Procesos guiados de cierre contable mensual y anual | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `audit-closing-kpi-controller` |
| **7** | Gestión de tesorería y bancos multimoneda | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `multicurrency-ias21-treasury` |
| **8** | Gestión de pagos a proveedores individual o masiva | [05-especificacion-operaciones-1-al-8.md](./docs/05-especificacion-operaciones-1-al-8.md) | `multicurrency-ias21-treasury` |
| **9** | Gestión de auditoría contable | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `audit-closing-kpi-controller` |
| **10** | Gestión de plan de cuentas contable | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `ifrs-accounting-engine` |
| **11** | Tablero de indicadores (KPIs) y constructor de fórmulas | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `audit-closing-kpi-controller` |
| **12** | Contabilidad y reportes multimoneda con relación contable | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `multicurrency-ias21-treasury` |
| **13** | Contabilidad basada en NIIF / NIC internacionales | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `ifrs-accounting-engine` |
| **14** | Altamente configurable (Cero datos quemados en código / CRUDs) | [04-matriz-maestra-operaciones-y-crud.md](./docs/04-matriz-maestra-operaciones-y-crud.md) | `svelte5-erp-architect` |
| **15** | Aplicación Multi-Empresa con separación RLS en PostgreSQL | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `postgres-jsonb-multitenant-dba` |
| **16** | Asientos contables multimoneda en `JSONB` de PostgreSQL | [06-especificacion-operaciones-9-al-16.md](./docs/06-especificacion-operaciones-9-al-16.md) | `postgres-jsonb-multitenant-dba` |

---

## 3. Cómo Activar los Agentes en Antigravity

Al abrir `C:\Users\carmo\projects\erp-specs` como tu **Active Workspace** en Antigravity:
1. El archivo `AGENTS.md` se carga automáticamente como regla maestra del proyecto.
2. Las 8 habilidades dentro de `.agents/skills/` quedan registradas por autodescubrimiento y se activarán bajo demanda según la tarea contable o de desarrollo que solicites.
