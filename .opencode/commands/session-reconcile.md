# `/session-reconcile` — Flujo inverso Jira → Docs

## Objetivo

Absorber ediciones o tickets creados directamente en Jira, resolver conflictos con decisión humana y actualizar los documentos fuente sin provocar bucles de sincronización.

## Precondiciones

- Proyecto sincronizado previamente (`last_sync` registrado en `triage/graph.yaml`).

## Agentes y skills

- CLI determinista para `pull` y `refresh-doc-hashes`.
- Agente `doc-reconciler` para enrutamiento por bloques de rol, clasificación `doc_impact` y delta documental.
- HITL obligatorio para conflictos Local vs Jira y para aprobar el `changelog-proposal`.

## Secuencia determinista obligatoria

1. **Pull incremental Jira → local**:
   ```bash
   plan-cli pull --project <KEY>
   ```
   Ejecuta JQL `project = <KEY> AND updated >= "<last_sync>"`, convierte ADF → Markdown preservando formato, registra tickets nuevos con ID local y actualiza `graph.yaml`. Si un ticket existente cambió en Jira y también localmente, el comando pausa y exige resolución HITL:
   - Ver diff.
   - Ganar Local (conservar edición local, marcar `updated`).
   - Ganar Jira (aplicar versión remota, marcar `synced`).
   - Abrir en VS Code para merge manual (`code --wait`) y revalidar.
   Incluir `--all` solo para una descarga inicial completa (Ruta B), no para el flujo incremental normal.
2. **Análisis de impacto y generación del delta**: invocar el agente `doc-reconciler`, que debe:
   - Enrutar cada cambio de ticket según el bloque `<!-- source: <rol> -->` alterado hacia el archivo y sección exacta de `docs/` en `sources`.
   - Clasificar tickets nuevos: si son puramente operativos, marcar `doc_impact: "none"` y no proponer cambios documentales.
   - Generar exclusivamente el delta aprobado/propuesto en:
     ```text
     projects/<KEY>/triage/reports/YYYY-MM-DD_changelog-proposal.md
     ```
     indicando qué se agrega, modifica o elimina en cada documento fuente.
3. **Aprobación HITL**: el humano revisa y aprueba total o parcialmente el `changelog-proposal`. No aplicar nada sobre `docs/` sin aprobación.
4. **Aplicación automática y actualización de hashes**: tras la aprobación, el agente `doc-reconciler` aplica únicamente los cambios aprobados sobre `docs/*.md` y luego ejecuta:
   ```bash
   plan-cli refresh-doc-hashes --project <KEY>
   ```
   Esto actualiza `sources[].hash` en `graph.yaml` para que el siguiente `/session-triage` no detecte esos cambios como nuevos (evita bucles).
5. **Verificación opcional de cierre**:
   ```bash
   plan-cli diff-impact --project <KEY>
   ```
   Confirmar que no quedan impactos pendientes en los documentos actualizados.

## Postcondiciones

- `backlog/`, `triage/graph.yaml` y `docs/` sincronizados con Jira.
- `triage/reports/YYYY-MM-DD_changelog-proposal.md` registrado.
- `sources[].hash` actualizados tras la aplicación del delta.

## Restricciones

- Prohibido llamar a Jira directamente o mediante integraciones externas; toda lectura/escritura a Jira pasa exclusivamente por `plan-cli pull`.
- No modificar `backlog/*.md` para conflictos sin resolución HITL.
- No aplicar cambios en `docs/` sin aprobación humana del proposal.
- No omitir `plan-cli refresh-doc-hashes` al finalizar la aplicación.
- Usar prefijo `YYYY-MM-DD_` solo en reportes bajo `triage/reports/`.
