# Documento de Requerimientos Funcionales (FRD)
## CLI de Planeación, Triage y Sincronización Bidireccional con Jira Cloud Free (MVP)

---

## 1. Propósito, Alcance y Principios Arquitectónicos

### 1.1 Propósito
Construir un **CLI independiente de planeación y estructura**, operado en local desde **VS Code + OpenCode** (mediante orquestación de sesiones, agentes y skills) y conectado a **Jira Cloud Free (*Team-managed*)**, que resuelva de extremo a extremo:
1. La ingesta de documentación heterogénea y mutable en Markdown (BRD, PRD, FRD, arquitectura, diseño UI/UX, exports de herramientas externas, reglas de cliente y reportes de QA).
2. El triage estructurado mediante un **grafo de estado y dependencias (`triage/graph.yaml`)** evitando el resumen excesivo o pérdida de detalle técnico.
3. La generación de tickets **100% autocontenidos**, estimados, clasificados y con formato enriquecido en Jira.
4. El cálculo automático del orden de ejecución (tareas independientes, paralelas y secuenciales) y la generación de propuestas de Sprints.
5. La sincronización **bidireccional y determinista** con Jira Cloud Free, manteniendo viva la documentación fuente ante cambios realizados directamente en Jira.

### 1.2 Desacoplamiento y Stack Tecnológico
* **Desacoplamiento estricto:** Este CLI es exclusivo de **planeación y estructura** y está completamente desacoplado del CLI actual de ejecución/desarrollo (`harness`). Ambos sistemas se comunican únicamente a través de **Jira** mediante un contrato estricto de etiquetas.
* **Stack tecnológico:** **TypeScript + Node.js** (librerías para conversión bidireccional Markdown ↔ ADF de Jira, parsers YAML/AST, validación de esquemas con Zod y TUI interactiva con Ink o `@clack/prompts`).
* **Frontera determinista vs. agéntica:**
  * **Código determinista (dentro del paquete npm del CLI):** Toda interacción con la API REST v3 de Jira, introspección de esquema, conversión Markdown ↔ ADF, *merge* seguro de etiquetas, ejecución en 2 pasadas, *checkpointing* por ticket, cálculo topológico del DAG, validación de ciclos, ajuste de Story Points a `0` al cancelar y generación de hashes/diffs.
  * **Agentes en OpenCode:** Exclusivamente tareas semánticas (análisis documental, mapeo N:1, redacción autocontenida, división de historias, clasificación, auditoría de gaps y generación/aplicación de deltas documentales). Los agentes invocan los comandos deterministas del CLI y nunca llaman directamente a Jira mediante skills/MCP externos.

### 1.3 Fuera del Alcance del MVP (Fase 2)
* **Sincronización en la nube (Google Drive):** La ingesta y exportación híbrida con Google Drive / Google Docs queda explícitamente fuera del MVP. En el MVP, todos los documentos fuente residen en local dentro de Git.

---

## 2. Estructura del Workspace Instalado (Post `npm install`)

Al instalar el CLI mediante `npm install` (global o local), el código fuente determinista, los paquetes base por defecto y las plantillas residen dentro del paquete npm. El repositorio de trabajo donde el usuario opera sus proyectos queda limpio y dedicado exclusivamente a la creación y mantenimiento del triage y planeación:

```text
/mi-workspace-planeacion
├── .env                                            # Credenciales Jira (ignorado por Git)
├── .gitignore
├── package.json                                    # Referencia al CLI instalado (si es instalación local)
├── .opencode/                                      # Instalado/actualizado automáticamente vía `plan-cli setup`
│   ├── commands/                                   # Comandos de sesión por flujo
│   │   ├── session-init.md
│   │   ├── session-audit.md
│   │   ├── session-triage.md
│   │   ├── session-plan.md
│   │   ├── session-sync.md
│   │   └── session-reconcile.md
│   ├── agents/                                     # Agentes especializados de responsabilidad única
│   │   ├── doc-analyst.md
│   │   ├── backlog-architect.md
│   │   ├── dependency-planner.md
│   │   └── doc-reconciler.md
│   └── skills/                                     # Skills controlados y versionados por la herramienta
│       ├── ears-criteria/
│       ├── story-splitter/
│       ├── harness-classifier/
│       └── jira-package-mapper/
├── custom-packages/                                # (Opcional) Paquetes propios o sobrescritos por el usuario
└── projects/
    └── <project-key>/                              # Directorio aislado por cada proyecto de Jira
        ├── project.yaml                            # Configuración del proyecto, paquete, estados, sprints y reglas
        ├── docs/                                   # Documentos fuente mutables (BRD, PRD, FRD, UI, System Design, etc.)
        ├── triage/                                 # Estado vivo del triage + reportes históricos
        │   ├── jira-schema.json                    # Snapshot vivo del esquema real de Jira (SIN fecha)
        │   ├── graph.yaml                          # Grafo maestro vivo de nodos, sources y relaciones (SIN fecha)
        │   └── reports/                            # Fotografías históricas de corte (CON fecha)
        │       ├── YYYY-MM-DD_audit-report.md
        │       ├── YYYY-MM-DD_triage-plan.md
        │       ├── YYYY-MM-DD_sprints-plan.md
        │       └── YYYY-MM-DD_changelog-proposal.md
        └── backlog/                                # 1 archivo Markdown autocontenido por ticket (SIN fecha)
            ├── EP-01.md
            ├── FT-01.md
            ├── US-01.md
            ├── TK-01.md
            └── BG-01.md
```

### 2.1 Convención de Nombres (Estado Vivo vs. Histórico)
* **Archivos vivos (SIN fecha en el nombre):** `backlog/*.md`, `triage/graph.yaml` y `triage/jira-schema.json` mantienen nombres estables porque `graph.yaml` los referencia por ruta fija y Git provee el historial y `git diff` exacto de cada cambio.
* **Reportes y planes de corte (CON fecha `YYYY-MM-DD_` en el nombre):** `audit-report.md`, `triage-plan.md`, `sprints-plan.md` y `changelog-proposal.md` se almacenan en `triage/reports/` con prefijo de fecha para conservar fotografías históricas comparables en el tiempo.

---

## 3. Configuración, Credenciales y Contratos de Datos

### 3.1 Credenciales (`.env`)
El archivo `.env` (ignorado por Git) contiene exclusivamente credenciales y endpoints de conexión:
* `JIRA_BASE_URL`
* `JIRA_EMAIL`
* `JIRA_API_TOKEN`
* Soporte opcional para perfiles nombrados (ej. `JIRA_PROFILE_<NOMBRE>_*`) si se operan múltiples instancias de Jira.

### 3.2 Configuración por Proyecto (`projects/<KEY>/project.yaml`)
Todo valor de configuración reside en `project.yaml` y es versionado en Git:

```yaml
project_key: "PROYA"
project_id: "10042"
name: "Nombre del Proyecto"
jira_profile: "default"
package: "product-feature"              # scrum-standard | product-feature | maintenance-support | custom

# Niveles y tipos activos (sugeridos en init, editables por el usuario)
hierarchy:
  - level: 1
    type: "Epic"
    id_prefix: "EP"
  - level: 2
    type: "Feature"                     # En Jira Free: Custom Issue Type estándar enlazado vía link
    id_prefix: "FT"
    parent_type: "Epic"
    child_link_type: "Implements"
  - level: 3
    type: "Story"
    id_prefix: "US"
    parent_type: "Epic"

standalone_types:
  - type: "Task"
    id_prefix: "TK"
  - type: "Bug"
    id_prefix: "BG"
  - type: "Sub-task"
    id_prefix: "ST"

# Mapeo explícito de estados reales en Jira
status_mapping:
  deprecated_status: "Cancelled / Won't Do"
  active_or_done_categories: ["In Progress", "Done"]   # Disparadores de alerta HITL en /session-sync

# Parámetros para generación de Sprints sugeridos
sprint_planning:
  duration_weeks: 2
  velocity_points: 20
  developers_count: 2

# Reglas de estimación (configurables por proyecto)
estimation:
  story:
    scale: [1, 2, 3, 5, 8, 13]
    max_points_before_split: 5          # Límite duro: si calcula 8 o 13, dividir obligatoriamente
  epic:
    metrics: ["rollup_points", "tshirt_size", "sprint_range"]
  feature:
    metrics: ["rollup_points", "tshirt_size", "sprint_range"]
  task:
    metric: "hours_or_tshirt"           # Configurable a fibonacci si el proyecto lo requiere
  bug:
    metric: "severity_x_priority"       # Sin sumar Story Points por defecto

# Plantillas de contenido por tipo (configurables por proyecto)
templates:
  story_default:
    acceptance_criteria_format: "EARS"
    include_dor: true
    include_dod: true

# Documentos transversales que aplican a todo el proyecto
global_context:
  - "docs/ARCH-convenciones.md"

# Única excepción a autocontención: docs que vivirán dentro del repo de código del proyecto
repo_embedded_docs:
  - "docs/system-design.md"
```

### 3.3 Grafo Maestro de Triage (`triage/graph.yaml`)
Fuente de verdad local de alcance, trazabilidad N:1, relaciones, hashes y sincronización:

```yaml
project_key: "PROYA"
last_sync: "2026-12-22T10:00:00Z"

# Esquema custom propuesto durante init o triage (solo se crea en Jira si approved: true)
proposed_schema:
  issue_types:
    - name: "Feature"
      hierarchy_level: 0                # Nivel estándar en Jira Free
      approved: true
  link_types:
    - name: "Implements"
      inward: "is implemented by"
      outward: "implements"
      approved: true

nodes:
  EP-01:
    type: "Epic"
    file: "backlog/EP-01.md"
    jira_key: "PROYA-10"
    status: "synced"                    # draft | approved | updated | synced | deprecated | conflict
    content_hash: "sha256:..."
    labels:
      planning: ["workstream:core"]
      harness: ["harness:architecture", "harness:ready"]
    sources:
      - path: "docs/BRD.md#objetivos-pagos"
        role: "business"
        hash: "sha256:..."

  US-01:
    type: "Story"
    file: "backlog/US-01.md"
    jira_key: "PROYA-11"
    parent: "EP-01"
    status: "updated"
    story_points: 5
    execution_order: "wave-1"           # independent | wave-1..N
    content_hash: "sha256:..."
    labels:
      planning: ["wave-1"]
      harness: ["harness:ready"]
    sources:
      - path: "docs/FRD-pagos.md#checkout"
        role: "functional"
        hash: "sha256:..."
      - path: "docs/ARCH-convenciones.md#idempotencia"
        role: "architecture"
        hash: "sha256:..."
      - path: "docs/UI-checkout.md#modal-tarjeta"
        role: "ui"
        hash: "sha256:..."

relations:
  - from: "US-01"
    type: "Blocks"
    to: "US-02"
    synced: false
  - from: "US-01"
    type: "Implements"
    to: "FT-01"
    synced: true
```

### 3.4 Estructura de un Ticket Local (`backlog/<ID>.md`)
Cada ticket contiene frontmatter YAML mínimo sincronizado con `graph.yaml` y cuerpo en Markdown con bloques delimitados por rol (`<!-- source: <rol> -->`) para permitir ediciones quirúrgicas:

```markdown
---
local_id: "US-01"
jira_key: "PROYA-11"
type: "Story"
title: "Procesamiento idempotente de checkout con tarjeta"
story_points: 5
execution_order: "wave-1"
---

## Historia de Usuario
Como **usuario autenticado**, quiero pagar mi orden con tarjeta de forma segura para confirmar mi compra sin cargos duplicados.

## Contexto Funcional y Reglas de Negocio
<!-- source: functional -->
...

## Lineamientos Técnicos y de Arquitectura
<!-- source: architecture -->
...

## Especificaciones de UI / UX
<!-- source: ui -->
...

## Criterios de Aceptación (EARS)
<!-- source: functional -->
- **When** el usuario envía el formulario de pago con datos válidos, **the system shall** enviar una clave de idempotencia única al procesador.
- **If** ocurre un timeout de red, **then the system shall** reintentar con la misma clave sin generar doble cobro.

## Definition of Ready (DoR)
- [x] Reglas de negocio y payload validados.
- [x] Especificación UI adjunta en este ticket.

## Definition of Done (DoD)
- [ ] Pruebas unitarias y de integración aprobadas.
- [ ] Validado en ambiente de QA.
```

---

## 4. Ingesta Documental, Autocontención, Estimación y Formato ADF

### 4.1 Ingesta Agnóstica al Formato
* El sistema debe procesar tanto documentos estructurados generados previamente (BRD, PRD, FRD en Markdown) como documentos arbitrarios y cambiantes según el proyecto o plataforma: exports de **Figma**, **Google Stitch**, sistemas de diseño, reglas de negocio entregadas por clientes, documentación técnica de plataformas específicas y reportes de QA.

### 4.2 Trazabilidad Multifile (Relación N:1)
* Un mismo ticket puede originarse de múltiples archivos fuente tipados por rol (`functional`, `architecture`, `ui`, `business`, `qa`, etc.).
* Cuando solo cambia un archivo fuente (ej. `UI-checkout.md`), el agente actualiza únicamente la sección delimitada `<!-- source: ui -->` del ticket afectado sin reescribir el resto.
* En el flujo inverso (`Jira → Docs`), las ediciones realizadas dentro de un bloque delimitado se enrutan al documento fuente correspondiente a ese rol.

### 4.3 Autocontención Estricta de Objetos de Desarrollo
* El CLI de ejecución (`harness`) consume los requerimientos directamente de la **User Story, Task o Bug** que está trabajando y **no** lee información de los padres ni de objetos enlazados en Jira.
* Por esta razón, todo objeto de desarrollo debe generarse **100% autocontenido**, incluyendo toda la información necesaria para que el desarrollo nazca y se ejecute de forma autónoma.
* **Única excepción permitida:** Documentos extensos declarados explícitamente en `project.yaml` bajo `repo_embedded_docs` (ej. *System Design* u otros documentos específicos que se agregarán al repositorio de código del proyecto), los cuales podrán referenciarse por ruta y sección exacta para evitar sobresaturar la descripción del ticket.

### 4.4 Formato Enriquecido en Jira (Markdown ↔ ADF)
* Todas las descripciones de los objetos en Jira deben renderizarse con estructura visual clara y profesional en **Atlassian Document Format (ADF)**: títulos jerárquicos (`H2`/`H3`), **negritas**, *itálicas*, <u>subrayados</u> (soportando explícitamente `<u>...</u>` → marca `underline` de ADF), tablas, listas y bloques de código.
* La conversión inversa (ADF → Markdown durante `pull`) debe preservar estas marcas sin degradar el documento.

### 4.5 Reglas de Estimación por Tipo de Objeto
* **User Stories:** Escala Fibonacci (`1, 2, 3, 5, 8, 13`) con **límite duro en 5 puntos**. Si el autocálculo arroja `8` o `13`, el agente debe dividir la historia automáticamente en múltiples User Stories de ≤ 5 puntos preservando la trazabilidad.
* **Epics y Features (defaults configurables):** Roll-up automático de Story Points de hijos + T-Shirt Size (`XS / S / M / L / XL`) + rango estimado de Sprints (calculado con `velocity_points`) + nivel de complejidad/riesgo opcional.
* **Tasks (default configurable):** Horas estimadas o T-Shirt Size (configurable a Fibonacci por proyecto si se requiere).
* **Bugs (default configurable):** Matriz de **Severidad × Prioridad** (`Critical / High / Medium / Low`) + horas estimadas opcionales (sin sumar Story Points por defecto).

---

## 5. Contrato de Etiquetas con `harness` y Reglas de Estados en Jira Free

### 5.1 Separación de Trabajo y Coexistencia Segura
* El CLI de planeación crea tickets para todo tipo de trabajo del proyecto: desarrollo/código, negocio/management, UI/UX, configuración manual, etc.
* Utiliza etiquetas propias de planeación (`wave-1..N`, `independent`, `workstream:management`, `workstream:manual-config`, etc.) que `harness` ignora por diseño.
* **Regla técnica obligatoria de *merge* de etiquetas:** Al sincronizar etiquetas hacia Jira (`PUT`), el CLI de planeación **siempre consulta las etiquetas actuales del ticket y realiza un *merge***, preservando intacta cualquier etiqueta externa existente (como etiquetas operativas administradas internamente por `harness`). Nunca sobrescribe el array completo de etiquetas.

### 5.2 Definiciones Exactas de Etiquetas `harness:`
El CLI de planeación respeta estrictamente las definiciones vigentes del CLI de ejecución:

* **`harness:ready`** — Significado funcional: *"este ticket está listo para que el CLI lo tome"*.
  * `harness list` solo muestra tickets que tienen esta etiqueta.
  * `harness scan <padre>` solo incorpora hijos que tienen esta etiqueta; los hijos sin ella quedan en Jira sin entrar al flujo y se avisan como omitidos.
  * Distingue tickets preparados de tickets en borrador o a la espera de refinamiento.
  * **Regla en `/session-triage`:** El agente propone `harness:ready` **marcada por defecto cuando el ticket cumple con su DoR**, y el humano la confirma o desmarca durante la validación HITL.
* **`harness:dev`** — Significado funcional: *"Task de desarrollo normal"*.
  * Aplica a tickets de tipo `Task` (también puede agregarse a `Bug` creados por el CLI, aunque el tipo `Bug` ya define su comportamiento).
  * Indica implementación estándar y es el comportamiento por defecto si una `Task` no tiene `spike` ni `design`.
* **`harness:design`** — Significado funcional: *"Task de diseño"*.
  * Indica trabajo de diseño enfocado en aspectos de diseño (componentes visuales, especificaciones, assets, referencias) en lugar de un desarrollo normal.
* **`harness:spike`** — Significado funcional: *"Task de investigación / spike"*.
  * Indica investigación exploratoria enfocada en alcance de investigación, hallazgos, riesgos, recomendación y estimación. Se trata como trabajo de solo lectura/investigación y no está pensado para modificar código de producto.
* **`harness:architecture`** — Significado funcional: *"Epic base de arquitectura del proyecto"*.
  * Marca el Epic que `harness` usa como referencia/base para el trabajo arquitectónico del proyecto.
* **Precedencia funcional en Tasks:** Si una `Task` tuviera varias etiquetas de tipo, se interpreta primero `spike`, luego `design`, luego `dev`; si no tiene ninguna, se asume `dev`.
* **Resumen funcional por objeto:**
  * *Epic:* `harness:architecture`, `harness:ready`.
  * *Story / Sub-task:* `harness:ready` (el resto de etiquetas de tipo no cambia su comportamiento).
  * *Task:* `harness:ready` y una de `harness:dev` / `harness:design` / `harness:spike` (o ninguna → `dev`).
  * *Bug:* `harness:ready` (puede llevar `harness:dev`, pero su comportamiento se define por ser `Bug`).

### 5.3 Estados en Jira Free, Dashboards y Regla de Cancelación
* En **Jira Cloud Free (*Team-managed*)** se pueden crear múltiples estados custom por proyecto, asignando obligatoriamente cada uno a una de las 3 categorías base de Jira (`To Do`, `In Progress`, `Done`).
* Los reportes de **Velocity**, **Burndown** y el avance de **Epics** en Jira calculan el progreso usando las categorías base (sumando Story Points de todo lo que entra en categoría `Done`).
* **Regla obligatoria de cancelación/deprecación:** Los tickets **nunca se borran** en Jira. Cuando un requerimiento se elimina de la documentación, el CLI:
  1. Transiciona el ticket al estado configurado (`Cancelled / Won't Do`).
  2. Pone sus **Story Points en `0`** para evitar inflar la velocidad en los dashboards de Jira.
  3. Elimina sus relaciones `Blocks` para no bloquear las olas de ejecución.
  4. Publica un **comentario automático de justificación** indicando qué documento cambió.

---

## 6. Paquetes Base (Presets de Configuración)

Todos los paquetes integran de forma nativa desde el día 1 el trabajo de discovery, arquitectura, UI/UX, management y configuración manual (mediante `Task` con `harness:spike`, `harness:design`, `workstream:*` y Epic `harness:architecture`), evitando cambios de flujo tras el arranque del proyecto.

*(Restricción de Jira Free: la jerarquía nativa está limitada a 3 niveles `Epic → Estándar → Sub-task`. Cualquier nivel intermedio como `Feature` se modela como Custom Issue Type de nivel estándar vinculado mediante Issue Link).*

### 6.1 `scrum-standard` (Proyectos pequeños y medianos — ciclo completo)
* **Objetos y jerarquía:** `Epic` → `Story`, `Task`, `Bug` → `Sub-task`.
* **Estados (y categoría Jira):**
  * *To Do:* `Backlog`, `In Refinement`, `Ready for Dev`.
  * *In Progress:* `In Progress`, `In Review`, `Ready for QA`, `Blocked`.
  * *Done:* `Done`, `Cancelled / Won't Do`.
* **Relaciones permitidas:** `Parent` (nativa), `Blocks / is blocked by`, `Relates to`, `Duplicates`.

### 6.2 `product-feature` (Proyectos grandes o multi-módulo — ciclo completo)
* **Objetos y jerarquía:** `Epic` → `Feature` *(Custom Issue Type nivel estándar)* → `Story`, `Task`, `Bug` → `Sub-task`.
* **Estados (y categoría Jira):** Mismos que `scrum-standard` + `UAT / Client Review` (*In Progress*).
* **Relaciones permitidas:** Mismas que `scrum-standard` + **`Implements / is implemented by`** (link custom para enlazar `Story` → `Feature`) y **`Depends on`** (link custom).

### 6.3 `maintenance-support` (Soporte, mantenimiento o evolutivos continuos)
* **Objetos y jerarquía:** `Epic` (opcional, por módulo o trimestre) → `Bug`, `Task`, `Story` → `Sub-task`.
* **Estados (y categoría Jira):**
  * *To Do:* `Triage / Backlog`.
  * *In Progress:* `In Progress`, `Ready for QA`.
  * *Done:* `Done`, `Cancelled / Won't Do`.
* **Relaciones permitidas:** `Parent`, `Blocks / is blocked by`, `Relates to`, `Duplicates`, **`Caused by`** (link custom para ligar Bugs a cambios previos).

---

## 7. Arquitectura de Agentes, Skills y Aprobación Humana (HITL)

### 7.1 Estrategia de Skills Controlados
Todos los skills son agregados, auditados y versionados dentro del paquete de la herramienta. Cada comando de sesión en `.opencode/commands/` declara explícitamente qué agentes y qué skills deben cargarse.

### 7.2 Agentes Especializados (Responsabilidad Única)
1. **`doc-analyst`:** Analiza documentación heterogénea, detecta deltas, realiza mapeo semántico en auditorías (individual y consolidado) y construye el Índice de Triage con fuentes N:1 por rol.
2. **`backlog-architect`:** Redacta tickets autocontenidos en Markdown enriquecido, aplica plantillas del paquete, ejecuta divisiones obligatorias (> 5 puntos) y asigna etiquetas de planeación y `harness:*`.
3. **`dependency-planner`:** Modela y reorganiza `Parent` y relaciones (`Blocks`, `Relates`, custom) en `graph.yaml` y asiste opcionalmente en el rebalanceo de Sprints.
4. **`doc-reconciler`:** Opera exclusivamente en el flujo inverso (`Jira → Docs`) generando el delta en `YYYY-MM-DD_changelog-proposal.md` y aplicando los cambios aprobados sobre `docs/*.md`.

### 7.3 Skills de Dominio
* **`ears-criteria`:** Reglas estrictas para redactar criterios de aceptación en formato EARS + DoR + DoD.
* **`story-splitter`:** Heurísticas para dividir User Stories de 8–13 puntos en múltiples Stories ≤ 5 puntos sin pérdida de alcance ni trazabilidad.
* **`harness-classifier`:** Aplica exactamente el contrato de etiquetas `harness:*` y su precedencia (`spike > design > dev`).
* **`jira-package-mapper`:** Valida tipos de objeto, estados y relaciones contra el paquete seleccionado en `project.yaml` y `triage/jira-schema.json`.

### 7.4 Aprobación Humana (HITL) Dual
El sistema soporta ambos modos, seleccionables por bandera:
* **Modo Archivo (`--mode=file`):** Escribe los `.md` en `backlog/`, actualiza `triage/graph.yaml` en estado `draft` y genera `triage/reports/YYYY-MM-DD_triage-plan.md` para revisión y edición por *diff* en VS Code antes de sincronizar.
* **Modo Interactivo (`--mode=interactive`):** TUI amigable en terminal que recorre cada validación **punto por punto** ofreciendo siempre tres acciones:
  1. **`[Enter]` Aprobar** *(opción por defecto)*.
  2. **`[E]` Abrir este ticket en VS Code para editarlo y volver** a la TUI.
  3. **`[X]` Descartar** el cambio.

---

## 8. Especificación Detallada de los 6 Flujos de Sesión

### Flujo 1: `/session-init` — Onboarding y Configuración de Proyecto
* **Objetivo General:** Dar de alta un proyecto aislado en el workspace local, validar su conectividad y esquema real en Jira Cloud Free, y establecer su línea base (`project.yaml`, `jira-schema.json` y `graph.yaml`) contemplando proyectos nuevos y existentes.
* **Precondiciones:** Workspace inicializado (`plan-cli setup`), archivo `.env` válido y `project_key` existente en Jira.

* **Subflujo 1.1 — Validación de Entorno y Credenciales**
  * *Objetivo Específico:* Confirmar conectividad, existencia del proyecto y permisos de API antes de ejecutar operaciones.
  * *Ejecutor:* CLI determinista (`plan-cli check-auth`).
  * *Reglas y casos borde:* Lee `.env`, consulta `GET /rest/api/3/project/{project_key}`, obtiene `project_id` y verifica permisos. Si el proyecto no existe o faltan permisos críticos, detiene el flujo indicando exactamente el permiso faltante.
* **Subflujo 1.2 — Introspección de Esquema Real (`pull-schema`)**
  * *Objetivo Específico:* Capturar la estructura real del proyecto en Jira eliminando valores *hardcodeados*.
  * *Ejecutor:* CLI determinista (`plan-cli pull-schema`).
  * *Reglas:* Descarga *Issue Types*, *Custom Fields* (identificando el ID exacto del campo Story Points), *Statuses* con sus `statusCategory` (`To Do` / `In Progress` / `Done`) e *Issue Link Types*. Escribe `triage/jira-schema.json`.
* **Subflujo 1.3 — Selección de Paquete Base y Configuración (`project.yaml`)**
  * *Objetivo Específico:* Configurar paquete, niveles de objetos, mapeo de estados, métricas, plantillas, parámetros de sprint y `repo_embedded_docs`.
  * *Ejecutor:* CLI interactivo + Skill `jira-package-mapper`.
  * *Reglas:* Sugiere niveles y paquete; el usuario confirma o ajusta. Mapea estados reales de `jira-schema.json` y registra cualquier tipo o link faltante en `proposed_schema` para aprobación HITL.
* **Subflujo 1.4 — Bifurcación: Proyecto Nuevo vs. Proyecto Existente**
  * *Objetivo Específico:* Inicializar `triage/graph.yaml` y `backlog/` de forma segura según el estado real de Jira.
  * *Ruta A — Proyecto Nuevo (sin objetos relevantes en Jira):*
    * *Ejecutor:* CLI determinista.
    * Crea `graph.yaml` vacío y carpetas `docs/` y `backlog/`. Si el humano aprobó `proposed_schema`, crea en Jira los tipos/links faltantes y refresca `jira-schema.json`.
  * *Ruta B — Proyecto Existente (con trabajo previo en Jira):*
    * *Ejecutor:* CLI determinista (`plan-cli pull --all`).
    * Descarga todos los tickets existentes en Jira (con `Parent` e `issuelinks`), convierte sus descripciones ADF → Markdown en `backlog/` y genera los nodos base en `graph.yaml` con `jira_key` y `content_hash`. Indica al usuario continuar con `/session-audit` antes de crear nuevos tickets.
* **Postcondiciones:** `project.yaml`, `triage/jira-schema.json` y `triage/graph.yaml` inicializados.

---

### Flujo 2: `/session-audit` — Auditoría de Cobertura, Alcance y Gaps
* **Objetivo General:** Comparar las descripciones y estructura reales del backlog existente contra la documentación local del proyecto —a nivel individual y consolidado— para detectar brechas, desviaciones y tickets huérfanos. *(Obligatorio tras `/session-init` en proyectos existentes y ejecutable en cualquier etapa del proyecto).*
* **Precondiciones:** Proyecto inicializado con tickets en `backlog/` y documentación presente en `docs/`.

* **Subflujo 2.1 — Mapeo Semántico (Descripciones de Tickets ↔ Docs)**
  * *Objetivo Específico:* Vincular cada ticket existente con sus archivos y secciones fuente en `docs/` analizando descripciones reales, no solo títulos o links.
  * *Ejecutor:* Agente `doc-analyst`.
  * *Reglas:* Propone `sources` tipados por rol (N:1) en `graph.yaml` e identifica tickets huérfanos en Jira sin respaldo en `docs/`.
* **Subflujo 2.2 — Auditoría Individual (Ticket vs. Documento)**
  * *Objetivo Específico:* Evaluar calidad, autocontención y fidelidad de cada ticket existente.
  * *Ejecutor:* Agente `doc-analyst` + Skill `ears-criteria`.
  * *Reglas:* Verifica por ticket: autocontención, criterios EARS, DoR/DoD, estimación ≤ 5 puntos en Stories y detección de desviación de alcance (*scope drift*) respecto a sus fuentes.
* **Subflujo 2.3 — Auditoría Consolidada (Backlog Completo vs. Docs)**
  * *Objetivo Específico:* Verificar la cobertura global de requerimientos y objetivos del proyecto.
  * *Ejecutor:* Agente `doc-analyst`.
  * *Reglas:* Cruza todos los requerimientos/objetivos de `docs/` contra el conjunto completo de tickets en `backlog/`, listando *gaps* sin cubrir y solapamientos entre tickets.
* **Subflujo 2.4 — Reporte Histórico y Aprobación HITL**
  * *Objetivo Específico:* Generar un diagnóstico accionable y aprobar el mapeo inicial en `graph.yaml`.
  * *Ejecutor:* CLI + HITL.
  * *Reglas:* Genera `triage/reports/YYYY-MM-DD_audit-report.md` con acciones sugeridas (crear faltantes, enriquecer existentes, cerrar huérfanos). El humano valida el mapeo en `graph.yaml` para habilitar `/session-triage`.
* **Postcondiciones:** `graph.yaml` mapeado semánticamente y reporte `YYYY-MM-DD_audit-report.md` generado.

---

### Flujo 3: `/session-triage` — Ingesta Documental y Descomposición
* **Objetivo General:** Transformar documentación nueva, modificada o eliminada en tickets autocontenidos, estimados, clasificados y relacionados en el workspace local, sin modificar Jira todavía.
* **Precondiciones:** Proyecto inicializado y archivos `inputs` o rango `git diff` especificado.

* **Subflujo 3.1 — Detección de Alcance e Impacto (Diff & Hashing)**
  * *Objetivo Específico:* Identificar con precisión qué archivos/secciones cambiaron y qué nodos existentes se ven afectados.
  * *Ejecutor:* CLI determinista.
  * *Reglas:* Calcula hashes de `inputs` o `git diff`, compara contra `sources[].hash` en `graph.yaml` y produce un manifiesto de impacto (archivos nuevos, modificados con sus nodos vinculados, y eliminados).
* **Subflujo 3.2 — Análisis Documental Multifile (N:1) e Índice de Triage**
  * *Objetivo Específico:* Consolidar múltiples fuentes en unidades lógicas de trabajo sin comprimir ni omitir detalle técnico.
  * *Ejecutor:* Agente `doc-analyst`.
  * *Reglas:* Lee el manifiesto de impacto y `global_context`. Emite primero un **Índice de Triage** (tickets a crear, actualizar o deprecar con sus fuentes por rol) antes de redactar cada ticket individualmente.
* **Subflujo 3.3 — Redacción Autocontenida, División y Clasificación**
  * *Objetivo Específico:* Crear o actualizar quirúrgicamente cada archivo en `backlog/<ID>.md`.
  * *Ejecutor:* Agente `backlog-architect` + Skills `ears-criteria`, `story-splitter`, `harness-classifier`, `jira-package-mapper`.
  * *Reglas:* En actualizaciones, edita únicamente el bloque `<!-- source: <rol> -->` afectado; garantiza autocontención total (salvo `repo_embedded_docs`); aplica formato Markdown enriquecido; divide obligatoriamente Stories > 5 puntos; asigna etiquetas de planeación y `harness:*` (proponiendo `harness:ready` marcada por defecto si cumple DoR).
* **Subflujo 3.4 — Modelado de Dependencias y Relaciones**
  * *Objetivo Específico:* Definir o reorganizar `Parent`, `Blocks`, `Relates` y links custom en `graph.yaml`.
  * *Ejecutor:* Agente `dependency-planner`.
  * *Reglas:* Actualiza `parent` y `relations`, marca nodos como `draft`, `updated` o `deprecated`, y registra cualquier tipo o link inexistente en `proposed_schema`.
* **Subflujo 3.5 — Validación Humana (HITL Dual)**
  * *Objetivo Específico:* Validar explícitamente cada ticket, relación, estimación y etiqueta `harness:ready`.
  * *Ejecutor:* CLI (`--mode=file` o `--mode=interactive`).
  * *Reglas:* Genera `triage/reports/YYYY-MM-DD_triage-plan.md`. En modo interactivo recorre punto por punto (`[Enter]` Aprobar [default], `[E]` Abrir en VS Code y volver, `[X]` Descartar). Pasa los ítems aprobados a estado `approved`.
* **Postcondiciones:** `backlog/*.md`, `graph.yaml` y reporte histórico de triage aprobados localmente.

---

### Flujo 4: `/session-plan` — Cálculo de Olas y Sprints Sugeridos
* **Objetivo General:** Calcular el orden óptimo de ejecución (independiente, paralelo, secuencial) y generar una propuesta de Sprints sin alterar el contenido de los tickets.
* **Precondiciones:** `graph.yaml` con nodos y aristas `Blocks` definidos, y `sprint_planning` configurado en `project.yaml`.

* **Subflujo 4.1 — Validación de Integridad del Grafo (DAG)**
  * *Objetivo Específico:* Verificar que las relaciones `Blocks` formen un grafo acíclico válido.
  * *Ejecutor:* CLI determinista (`plan-cli validate-graph`).
  * *Reglas y casos borde:* Detecta ciclos (ej. `US-01 → US-02 → US-01`) o referencias rotas/deprecadas. Si existe un ciclo, detiene el flujo mostrando las aristas involucradas para corrección.
* **Subflujo 4.2 — Ordenamiento Topológico y Etiquetado de Olas**
  * *Objetivo Específico:* Clasificar automáticamente cada ticket activo en `independent` o `wave-1..N`.
  * *Ejecutor:* CLI determinista.
  * *Reglas:* Ejecuta *Kahn's Algorithm* sobre aristas `Blocks` activas (excluyendo nodos `deprecated`) y actualiza `execution_order` y las etiquetas `independent` / `wave-*` en `graph.yaml` y el frontmatter de cada ticket.
* **Subflujo 4.3 — Generación de Sprints Sugeridos y Roll-ups**
  * *Objetivo Específico:* Distribuir tickets en Sprints respetando olas, velocidad y paralelismo.
  * *Ejecutor:* CLI determinista (+ opcional Agente `dependency-planner` para rebalanceo).
  * *Reglas:* Genera `triage/reports/YYYY-MM-DD_sprints-plan.md` respetando dependencias entre olas, `velocity_points`, `duration_weeks` y `developers_count`. Calcula roll-up de Story Points y rango estimado de sprints para Epics y Features.
* **Postcondiciones:** Etiquetas de orden actualizadas y reporte histórico `YYYY-MM-DD_sprints-plan.md` generado.

---

### Flujo 5: `/session-sync` — Sincronización Determinista hacia Jira
* **Objetivo General:** Reconciliar el estado aprobado del workspace local hacia Jira Cloud Free protegiendo trabajo activo, dashboards, etiquetas externas y tolerando fallos parciales.
* **Precondiciones:** Cambios en estado `approved` dentro de `graph.yaml` y conexión válida a Jira.

* **Subflujo 5.1 — Pre-check de Estado Vivo en Jira (HITL)**
  * *Objetivo Específico:* Detectar si algún ticket a modificar o deprecar ya está en curso o cerrado en Jira antes de sobrescribirlo.
  * *Ejecutor:* CLI determinista + HITL.
  * *Reglas:* Consulta el estado actual en Jira de los nodos con `jira_key != null`. Si el estado pertenece a `In Progress` o `Done`, pausa y solicita decisión humana por ticket: (1) Actualizar descripción + agregar comentario de alerta, (2) Crear nueva Story de ajuste enlazada con `Relates to`, o (3) Descartar cambio.
* **Subflujo 5.2 — Sincronización de Esquema Propuesto**
  * *Objetivo Específico:* Crear en Jira los *Custom Issue Types* o *Custom Link Types* aprobados.
  * *Ejecutor:* CLI determinista.
  * *Reglas:* Ejecuta `POST` únicamente sobre ítems de `proposed_schema` con `approved: true` y refresca `triage/jira-schema.json`.
* **Subflujo 5.3 — Pasada 1: Nodos, ADF, Merge de Etiquetas, Cancelaciones y Checkpointing**
  * *Objetivo Específico:* Crear o actualizar todos los nodos en orden jerárquico de manera resiliente.
  * *Ejecutor:* CLI determinista.
  * *Reglas:*
    * Ordena nodos top-down según la jerarquía del proyecto.
    * Convierte Markdown → **ADF enriquecido** (H2/H3, negritas, itálicas, subrayado `underline`, tablas, listas, código).
    * Realiza **merge de etiquetas** conservando intacta cualquier etiqueta externa existente en el ticket.
    * Para nodos `deprecated`: transiciona a `Cancelled / Won't Do`, establece **Story Points en `0`** y publica comentario de justificación.
    * **Checkpointing por ticket:** Inmediatamente después de cada ticket sincronizado con éxito, persiste `jira_key`, `status: "synced"` y `content_hash` en `graph.yaml`. Si ocurre un fallo parcial, la siguiente ejecución reanuda exactamente desde el ticket fallido sin duplicar los anteriores.
* **Subflujo 5.4 — Pasada 2: Reconciliación Completa de Relaciones**
  * *Objetivo Específico:* Alinear `Parent` e `issuelinks` en Jira con el estado exacto de `graph.yaml`.
  * *Ejecutor:* CLI determinista.
  * *Reglas:* Consulta los `issuelinks` actuales en Jira por nodo, elimina (`DELETE /rest/api/3/issueLink/{id}`) los links que ya no existen en `graph.yaml` (incluyendo `Blocks` de tickets cancelados), crea (`POST /rest/api/3/issueLink`) los faltantes y actualiza `last_sync`.
* **Postcondiciones:** Jira refleja exactamente el grafo local y `graph.yaml` queda con `status: "synced"`, hashes y `last_sync` actualizados.

---

### Flujo 6: `/session-reconcile` — Flujo Inverso (Jira → Docs)
* **Objetivo General:** Absorber ediciones o tickets creados directamente en Jira, resolver conflictos con decisión humana y actualizar los documentos fuente sin provocar bucles de sincronización.
* **Precondiciones:** Proyecto sincronizado previamente (`last_sync` registrado en `graph.yaml`).

* **Subflujo 6.1 — Pull Incremental y Conversión ADF → Markdown**
  * *Objetivo Específico:* Descargar únicamente tickets modificados o nuevos desde el último sync.
  * *Ejecutor:* CLI determinista (`plan-cli pull`).
  * *Reglas:* Ejecuta JQL `project = <KEY> AND updated >= "<last_sync>"`, convierte ADF → Markdown preservando formato enriquecido, y detecta cambios en descripción, `Parent`, `issuelinks` y tickets nuevos creados directo en Jira.
* **Subflujo 6.2 — Detección y Resolución de Conflictos (HITL Obligatorio)**
  * *Objetivo Específico:* Evitar pérdida silenciosa de trabajo cuando un ticket cambió simultáneamente en Jira y en local.
  * *Ejecutor:* CLI determinista + HITL.
  * *Reglas:* Compara el hash actual del `.md` local contra el `content_hash` del último sync. Si ambos cambiaron, **siempre decide el humano** mediante diff interactivo (elegir versión o abrir en VS Code para merge manual). Actualiza `backlog/*.md` y `graph.yaml`.
* **Subflujo 6.3 — Análisis de Impacto y Generación del Delta Documental**
  * *Objetivo Específico:* Proponer únicamente las modificaciones puntuales necesarias sobre los documentos fuente.
  * *Ejecutor:* Agente `doc-reconciler`.
  * *Reglas:* Para tickets modificados, enruta el cambio según el bloque `<!-- source: <rol> -->` alterado hacia el archivo/sección exacta en `docs/`. Para tickets nuevos, clasifica si tienen impacto documental o si son puramente operativos (`doc_impact: "none"`). Genera `triage/reports/YYYY-MM-DD_changelog-proposal.md` conteniendo **únicamente el delta** (qué se agregará, modificará o eliminará).
* **Subflujo 6.4 — Aprobación HITL y Aplicación Automática sobre `docs/`**
  * *Objetivo Específico:* Aplicar los cambios aprobados sobre los archivos Markdown fuente evitando bucles en el siguiente triage.
  * *Ejecutor:* HITL → CLI / Agente `doc-reconciler`.
  * *Reglas:* El humano revisa y aprueba (total o parcialmente) el delta en `YYYY-MM-DD_changelog-proposal.md`. Una vez aprobado, el CLI/agente **aplica automáticamente** los cambios sobre los archivos `.md` en `docs/` y actualiza `sources[].hash` en `graph.yaml` para que el siguiente `/session-triage` no los detecte como cambios nuevos.
* **Postcondiciones:** `backlog/`, `graph.yaml` y `docs/` quedan sincronizados con Jira y el reporte histórico del delta queda registrado.

---

## 9. Catálogo de Comandos Deterministas del CLI y Endpoints de Jira REST API v3

### 9.1 Comandos del CLI (`plan-cli`)
| Comando | Responsabilidad Determinista |
| :--- | :--- |
| `plan-cli setup` | Instala/actualiza `.opencode/` (comandos, agentes y skills versionados) en el workspace. |
| `plan-cli check-auth --project <KEY>` | Valida `.env`, existencia del proyecto y permisos en Jira. |
| `plan-cli pull-schema --project <KEY>` | Genera/actualiza `triage/jira-schema.json` desde Jira. |
| `plan-cli init --project <KEY>` | Crea `project.yaml`, aplica paquete base y ejecuta Ruta A o Ruta B. |
| `plan-cli impact --project <KEY> [--inputs ... \| --diff ...]` | Calcula hashes y emite el manifiesto de impacto para `/session-triage`. |
| `plan-cli review --project <KEY> --mode <file\|interactive>` | Ejecuta la validación HITL (genera `triage-plan.md` o lanza TUI punto por punto). |
| `plan-cli validate-graph --project <KEY>` | Valida integridad del DAG y detecta ciclos en `Blocks`. |
| `plan-cli plan-sprints --project <KEY>` | Ejecuta Kahn's Algorithm, asigna `wave-*` / `independent` y genera `YYYY-MM-DD_sprints-plan.md`. |
| `plan-cli sync --project <KEY>` | Pre-check HITL, esquema propuesto, Pasada 1 (con checkpointing), cancelaciones y Pasada 2 (relaciones). |
| `plan-cli pull --project <KEY> [--all]` | Descarga tickets modificados/nuevos (o todos en `--all`), convierte ADF → MD y resuelve conflictos HITL. |

### 9.2 Endpoints Principales de Jira Cloud REST API v3
* **Proyecto y estados:** `GET /rest/api/3/project/{projectIdOrKey}`, `GET /rest/api/3/project/{projectIdOrKey}/statuses`.
* **Esquema de tipos y campos:** `GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes`, `GET /rest/api/3/issue/createmeta/{projectIdOrKey}/issuetypes/{issueTypeId}`, `POST /rest/api/3/issuetype`.
* **Tipos de relaciones:** `GET /rest/api/3/issueLinkType`, `POST /rest/api/3/issueLinkType`.
* **Tickets y transiciones:** `POST /rest/api/3/issue`, `GET /rest/api/3/issue/{issueIdOrKey}`, `PUT /rest/api/3/issue/{issueIdOrKey}`, `GET /rest/api/3/issue/{issueIdOrKey}/transitions`, `POST /rest/api/3/issue/{issueIdOrKey}/transitions`, `POST /rest/api/3/issue/{issueIdOrKey}/comment`.
* **Relaciones entre tickets:** `POST /rest/api/3/issueLink`, `DELETE /rest/api/3/issueLink/{linkId}`.
* **Búsqueda incremental (`pull`):** `POST /rest/api/3/search/jql`.