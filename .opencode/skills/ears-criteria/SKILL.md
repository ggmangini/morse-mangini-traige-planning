---
name: ears-criteria
description: Reglas estrictas para criterios de aceptación EARS, checklist DoR/DoD y Markdown enriquecido.
---

# Skill `ears-criteria`

## Objetivo

Redactar y validar criterios de aceptación verificables en sintaxis **EARS** (Easy Approach to Requirements Syntax), junto con los checklists de **Definition of Ready (DoR)** y **Definition of Done (DoD)** y el formato Markdown enriquecido que se convierte a ADF en Jira.

## Sintaxis EARS obligatoria

Cada criterio debe usar uno de estos cinco patrones, en inglés estructural y con el detalle de negocio en el idioma del proyecto:

| Tipo | Patrón | Cuándo usarlo |
| --- | --- | --- |
| **Ubiquitous** | `The system shall <comportamiento>.` | Comportamiento permanente y siempre aplicable. |
| **Event-driven** | `When <evento/disparador>, the system shall <comportamiento>.` | Reacción a un evento o acción concreta. |
| **State-driven** | `While <estado>, the system shall <comportamiento>.` | Comportamiento condicionado por un estado persistente. |
| **Unwanted behavior** | `If <condición no deseada>, then the system shall <comportamiento>.` | Manejo explícito de errores, fallos o condiciones indeseadas. |
| **Optional feature** | `Where <característica opcional>, the system shall <comportamiento>.` | Comportamiento que aplica solo si una capacidad está habilitada. |

### Reglas estrictas

- Un criterio = un comportamiento observable y verificable. No agrupar múltiples comportamientos en una viñeta.
- Usar verbos verificables (`shall`, calcular, enviar, rechazar, mostrar, registrar); prohibir verbos ambiguos como "manejar bien", "optimizar" o "soportar correctamente".
- Incluir datos concretos, límites, estados, códigos de error y resultados esperados cuando la fuente los defina.
- No inventar reglas ausentes de las fuentes. Si falta información, marcarlo como gap explícito en el Índice de Triage o en DoR, no rellenarlo con suposiciones.
- Mantener trazabilidad a las fuentes mediante el bloque `<!-- source: functional -->` o el rol que corresponda.
- Los criterios de aceptación deben poder convertirse a pruebas automatizadas o pasos de QA sin contexto adicional.
- Cuando exista una regla de idempotencia, reintento, timeout o condición de error, incluir obligatoriamente un criterio **Unwanted behavior**.

### Ejemplo

```markdown
## Criterios de Aceptación (EARS)
<!-- source: functional -->
- **When** el usuario envía el formulario de pago con datos válidos, **the system shall** enviar una clave de idempotencia única al procesador.
- **While** el pago está en estado `pending`, **the system shall** impedir un segundo cobro para la misma orden.
- **If** ocurre un timeout de red, **then the system shall** reintentar con la misma clave sin generar doble cobro.
- **Where** el método de pago es tarjeta guardada, **the system shall** solicitar confirmación explícita del usuario.
- **The system shall** registrar la respuesta del procesador con su identificador de transacción.
```

## Checklist verificable de Definition of Ready (DoR)

| Verificación | Criterio de aceptación de la historia | Evidencia |
| --- | --- | --- |
| Valor y alcance claros | La historia describe un resultado de valor y un alcance acotado | Sección `## Historia de Usuario` |
| Autocontención | Contiene todas las reglas, datos y lineamientos necesarios para desarrollar sin leer padres ni links | Bloques completos; solo se permiten rutas de `repo_embedded_docs` |
| Fuentes N:1 mapeadas | Cada requisito proviene de fuentes con rol (`business`, `functional`, `architecture`, `ui`, `qa`, etc.) | `sources` en `graph.yaml` y bloques `<!-- source: <rol> -->` |
| Reglas de negocio | Matriz de reglas, validaciones, estados y excepciones documentadas | `## Contexto Funcional y Reglas de Negocio` |
| Arquitectura | Restricciones técnicas, contratos e idempotencia documentados | `## Lineamientos Técnicos y de Arquitectura` |
| UI/UX | Especificaciones de pantalla, componentes, estados y accesibilidad | `## Especificaciones de UI / UX` |
| Criterios EARS | Al menos un criterio verificable por comportamiento relevante | `## Criterios de Aceptación (EARS)` |
| Estimación | Story Points Fibonacci ≤ 5 | Frontmatter `story_points` y `graph.yaml` |
| Dependencias | `parent` y relaciones `Blocks` / otras modeladas | `graph.yaml` |
| Dependencias externas | No hay referencias fuera del ticket; solo `repo_embedded_docs` declaradas | `project.yaml` |

Si cualquier verificación falla, la etiqueta `harness:ready` **no** debe proponerse.

## Checklist verificable de Definition of Done (DoD)

- [ ] Criterios de aceptación EARS implementados y demostrados.
- [ ] Pruebas unitarias y de integración aprobadas, incluyendo caminos de error EARS.
- [ ] Validación funcional en ambiente de QA.
- [ ] Contratos de API, migraciones y documentación técnica actualizados cuando corresponda.
- [ ] Sin deuda técnica bloqueante ni comportamientos no cubiertos fuera de alcance.
- [ ] Ticket autocontenido actualizado si cambió una regla durante la implementación.
- [ ] `harness:ready` y demás etiquetas reflejan el estado real del ticket.

## Formato rico Markdown obligatorio

Toda descripción de ticket debe renderizarse profesionalmente y convertirse sin pérdida a ADF (`plan-cli sync`):

- Encabezados jerárquicos `##` y `###` (no usar `#` en el cuerpo del ticket).
- Negritas con `**texto**` e itálicas con `*texto*`.
- Subrayados explícitos con `<u>texto</u>` (se convierten a la marca `underline` de ADF).
- Tablas Markdown completas con fila de encabezado y separador (`| --- | --- |`).
- Listas ordenadas y no ordenadas, y bloques de código con lenguaje (` ```typescript `).
- Código inline con backticks.
- No usar HTML distinto de `<u>...</u>`; no usar imágenes externas no autocontenidas.

### Tabla de ejemplo

| Campo | Regla | Resultado esperado |
| --- | --- | --- |
| `idempotency_key` | única por intento de pago | **Rechazar** duplicados |
| `timeout` | 30 segundos | *Reintento* con la misma clave |
| `estado` | <u>pending</u> o `confirmed` | No permitir doble cobro |

## Prohibiciones

- No redactar criterios que dependan de leer el Epic padre, un Feature enlazado o comentarios de Jira.
- No resumir ni omitir reglas técnicas para acortar el ticket.
- No proponer `harness:ready` si algún ítem del DoR está incompleto.
