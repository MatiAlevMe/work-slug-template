# HANDOFF — agent-tooling-research

**Slug:** `agent-tooling-research` · **Actualizado:** `2026-12-01` · **Sesión:** ampliación de research y diseño de workflow · **Modo:** build

**Rama / base:** `main` integrada y publicada en `origin/main` · **Repos/remotos:** `work-slug-template` · **Puerta de aprobación:** instalar/probar herramientas y cambiar configuración

## Objetivo

Dejar documentada la evaluación de siete utilidades y tres capas de orquestación para desarrollo
agentico, con su compatibilidad con OpenCode, el diseño del workflow multi-agente y un protocolo de
trial. No se instala ni se prueba nada sin aprobación. Ver `PLAN.md`.

## Estado actual

- Fase y tarea del plan: P1–P5 documentadas; P6 pendiente.
- El research está sanitizado: sin nombres de repos privados, empleadores ni rutas locales.
- Estado por fase:

| Fase | Estado | Nota |
|---|---|---|
| P1 · Repos y licencias | Documentado y verificado | Fecha de corte 2026-12-01; API de GitHub contrastada para las diez |
| P2 · OpenCode | Documentado | Skills, MCP, CLI, plugin, ACP y subagentes |
| P3 · Riesgo/costo | Documentado | Matriz de utilidades y tabla aparte de capas |
| P4 · Trial | Protocolo | Sin ejecutar; gates extra para capas |
| P5 · Workflow | Documentado | `WORKFLOW.md` con preguntas, hipótesis y criterios |
| P6 · Salida durable | Pendiente | `guides/` y `knowledge/` al cerrar |

- Git: rama `docs/agent-tooling-research` integrada en `main` y publicada en `origin/main`; rama local
  eliminada.
- Repos externos: ninguno clonado ni instalado.
- Build, pruebas o artefactos: no ejecutado; este slug es documental.
- Pendiente inmediato: aprobar el primer trial.
- Pendiente de autorización: instalar, probar, cambiar configuración o publicar.
- Aprobación: el primer trial sigue **sin aprobar**.

### Deudas con fecha

Ninguna. No hay obligaciones con fecha en este slug.

## Decisiones tomadas por el usuario en esta sesión

| Decisión | Resultado |
|---|---|
| Rol de las tres herramientas | Capa de orquestación aparte, no utilidades de la matriz |
| Workflow objetivo | OpenCode local con worktrees y subagentes |
| Modo y modelo | Seguir en build con el modelo actual |
| Documentación | `RESEARCH.md` ampliado y `WORKFLOW.md` nuevo |

## Completado en esta sesión

- `RESEARCH.md`: sección de capa de orquestación con Gentle AI, Hermes Agent y OpenClaw; integración
  verificada (configurador nativo, ACP y plugin oficial de OpenCode); riesgos y recomendación.
- `WORKFLOW.md`: flujo objetivo, siete preguntas para Gentle AI, seis para Hermes y seis para OpenClaw,
  cinco hipótesis falsables, scorecard y cuatro experimentos propuestos.
- `PLAN.md`: alcance de diez herramientas, P5 de workflow y P6 de salida durable.
- `TRIALS.md`: trials 8–10, reglas para capas y presupuesto propuesto.
- `docs/README.md`: la fila del slug menciona el diseño de workflow.

**No se tocó:** configuración de OpenCode, herramientas externas, remoto ni historial.

## Verificación real

| Verificación | Resultado |
|---|---|
| lectura/contraste con Git | `main` limpia; rama `docs/agent-tooling-research` creada desde `main` |
| integración | Fast-forward de la rama a `main`; verificación final antes de publicar |
| publicación | `git push origin main` OK (`cd10f87..eb7416b`) |
| fuentes | README y docs de los tres repos; API de GitHub para stars, licencia y último push |
| datos de la matriz | 9.7k / 267.5k / 395.5k stars; las tres MIT; fecha 2026-12-01 |
| integración OpenCode | `opencode acp` documentado; plugin `@openclaw/opencode-provider` documentado |
| tablas Markdown | Revisadas en los documentos del slug |
| límites de tamaño | `PLAN.md` ≤300 y `HANDOFF.md` ≤175 líneas |
| `git diff --check` | OK |
| build/pruebas | No ejecutado: cambio documental |

**No verificado:** instalación real, comportamiento en Windows de Gentle AI (requiere Go 1.25.10+),
consumo de tokens, calidad de resultados, telemetría de Gentle AI y compatibilidad exacta con la
versión local de OpenCode. Todo eso requiere trial.

## Problemas conocidos y bloqueos

- No se ejecutaron trials; las recomendaciones son documentales.
- Gentle AI reescribe configuración del agente y en Windows exige un runtime Go.
- Hermes no tiene adaptador nativo de OpenCode; su integración exige pegamento.
- OpenClaw da acceso amplio al sistema y su valor depende de trabajar fuera del teclado.
- La licencia de Hypit sigue pendiente de revisión detallada.

## Decisiones pendientes

| Decisión | Opciones (recomendada primero) | Estado |
|---|---|---|
| Primer trial | Gentle AI en workspace; OfficeCLI; Hermes | Pendiente |
| Presupuesto | 90 min y $0; 1 semana; sin límite | Pendiente |
| Cuentas | Cuenta secundaria y datos sintéticos; cuenta principal | Pendiente |
| Capas a probar | Solo Gentle AI; Gentle AI + OpenClaw; las tres | Pendiente |

Al retomar, el agente pide estas decisiones con la herramienta `question` **antes de ejecutar**: una
pregunta por decisión, recomendada primero, y se detiene hasta tener respuesta. No se asume ninguna
aprobación por el texto del prompt.

## Siguiente acción

`[manual: usuario]` — Aprobar el primer trial: herramienta (recomendado Gentle AI en alcance
workspace), presupuesto de 90 min y $0, cuentas secundarias y datos sintéticos. Si se rechaza instalar
Go, aprobar OfficeCLI como alternativa. Evidencia: respuestas dadas en la herramienta `question` y
registradas en este handoff.

`[agente]` — Si la aprobación no consta, abrir `question` para las cuatro decisiones pendientes y
detenerse. Con aprobación, ejecutar el trial en una carpeta aislada, sin secretos ni datos personales,
registrar resultados reales en `TRIALS.md` y proponer la integración con OpenCode. No cambiar la
configuración global, no publicar la rama ni instalar nada fuera del alcance sin aprobación explícita.

Los dos bloques deben coincidir con el prompt de continuación.

## Criterios de aceptación pendientes

- [ ] Primer trial aprobado con herramienta, presupuesto y cuentas.
- [ ] Trial ejecutado en aislamiento y con rollback probado.
- [ ] Resultado documentado con evidencia real en `TRIALS.md`.
- [ ] Recomendación de integración (skill/MCP/ACP/plugin) y rollback.
- [ ] Guía durable extraída y slug archivado.

## Prompt de continuación

```text
Estamos en BUILD mode y continuamos `agent-tooling-research` en docs/work/agent-tooling-research/.
Lee AGENTS.md, docs/README.md, docs/PROJECT_CONTEXT.md, PLAN.md, HANDOFF.md, RESEARCH.md, WORKFLOW.md y TRIALS.md.
Revisa git status y la rama.

Acción manual: aprueba la herramienta, el presupuesto y las cuentas secundarias del primer trial; si
no está hecho, detente.
Acción de agente: si la aprobación no consta, pide las decisiones pendientes con la herramienta
`question` (una pregunta por decisión, recomendada primero) y detente. Con aprobación, ejecuta el trial
en una carpeta aislada, sin secretos ni datos personales, registra resultados reales en TRIALS.md y
propone la integración con OpenCode. No cambies la configuración global, no publiques la rama ni
instales nada fuera del alcance sin aprobación explícita.
```

## Referencias

- Plan: `PLAN.md`
- Research: `RESEARCH.md`
- Workflow: `WORKFLOW.md`
- Trials: `TRIALS.md`
- Contexto: `docs/PROJECT_CONTEXT.md`
- Roadmap: `docs/ROADMAP.md`
- Reglas: `AGENTS.md`
