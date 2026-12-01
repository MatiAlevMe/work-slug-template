# HANDOFF — agent-tooling-research

**Slug:** `agent-tooling-research` · **Actualizado:** `2026-12-01` · **Sesión:** auditoría y correcciones · **Modo:** documentación

**Rama / base:** `main` local (integrada desde `docs/agent-tooling-research`) · **Repos/remotos:** `work-slug-template` local · **Puerta de aprobación:** instalar/probar herramientas y cambiar configuración

## Objetivo

Dejar documentada la evaluación de siete herramientas de IA para desarrollo agentico y su
compatibilidad con OpenCode. No se instala ni se prueba nada en esta fase. Ver `PLAN.md`.

## Estado actual

- Fase y tarea del plan: P1–P4 documentadas; P5 preparada.
- El research está sanitizado: no contiene nombres de repos privados, empleadores ni rutas locales.
- Estado por fase:

| Fase | Estado | Nota |
|---|---|---|
| P1 · Repos y licencias | Documentado y verificado | Fecha de corte 2026-11-30; API de GitHub contrastada |
| P2 · OpenCode | Documentado | Skills, MCP, CLI y plataforma externa |
| P3 · Riesgo/costo | Documentado | Matriz y notas por herramienta |
| P4 · Trial | Protocolo | Sin ejecutar |
| P5 · Salida durable | Pendiente | `guides/` y `knowledge/` al cerrar |

- Git: integrado en `main` local desde `docs/agent-tooling-research`; sin push. El repo es público,
  pero `main` no se publica hasta que el research esté aprobado.
- Repos externos: ninguno clonado ni instalado.
- Build, pruebas o artefactos: no ejecutado; este slug es documental.
- Aprobación: instalar, probar o cambiar configuración requiere autorización explícita.

## Completado en esta sesión

- `PLAN.md`, `RESEARCH.md` y `TRIALS.md`.
- Matriz de siete herramientas con licencia, stars, integración y riesgo; la API de GitHub confirma
  que los siete repos existen y que stars/licencias coinciden con la fecha de corte.
- Recomendación inicial: OfficeCLI primero; career-ops como benchmark; Agent-Reach con cuenta
  secundaria; AI Website Cloner y Strix solo con autorización; Paperclip e Hypit diferidos.
- Protocolo de trial aislado, sin secretos ni datos personales.
- Research sanitizado para el template público: se retiraron nombres de repos privados y empleadores.

## Verificación real

| Verificación | Resultado |
|---|---|
| lectura/contraste con Git | Rama `docs/agent-tooling-research`; árbol limpio antes de escribir |
| fuentes | Repos y README consultados vía GitHub; stars y licencias contrastadas por API |
| tablas Markdown | Revisadas en los documentos del slug |
| build/pruebas principales | No ejecutado: cambio documental |
| verificaciones adicionales | Sin claves, rutas locales, datos personales ni nombres de repos privados |
| `git diff --check` | OK en los archivos modificados |

**No verificado:** instalación real, comportamiento en Windows, consumo de tokens, licencia de Hypit
en detalle, calidad de resultados y compatibilidad exacta de cada skill con la versión local de
OpenCode. Todo eso requiere trial.

## Problemas conocidos y bloqueos

- No se ejecutaron trials; las recomendaciones son preliminares.
- La licencia de Hypit es custom; revisar antes de cualquier uso.
- Agent-Reach copia sesiones del navegador; requiere cuenta secundaria y datos públicos.
- Strix y AI Website Cloner tienen riesgo legal/ético; solo activos propios o autorizados.
- Paperclip es una plataforma completa, no una herramienta pequeña; evaluar después.

## Decisiones para el usuario

| Decisión | Opciones (recomendada primero) | Estado |
|---|---|---|
| Primera herramienta a probar | OfficeCLI; career-ops; Agent-Reach | Pendiente |
| Presupuesto de trial | 1–2 h y $0; 1 semana; sin límite | Pendiente |
| Superficie de integración | Skill; MCP; CLI | Pendiente |
| Salida durable | `guides/` + `knowledge/`; solo `knowledge/`; archivar sin guía | Pendiente |
| Research sanitizado | Sin repos privados ni empleadores | Decidido |

## Siguiente acción

`[manual: usuario]` — Revisar `RESEARCH.md` y aprobar la lista de trials y el presupuesto. Confirmar
que se usarán cuentas secundarias y que no se probará nada contra sistemas de terceros. Evidencia:
decisión registrada en este handoff.

`[agente]` — Ejecutar el primer trial aprobado en una carpeta aislada, sin secretos en el repo,
registrar resultados en `TRIALS.md` y proponer la integración con OpenCode. No cambiar la configuración
global ni publicar la rama sin aprobación.

Los dos bloques deben coincidir con el prompt de continuación.

## Criterios de aceptación pendientes

- [ ] Lista de trials aprobada.
- [ ] Primer trial ejecutado con presupuesto y criterios.
- [ ] Resultado documentado con evidencia real.
- [ ] Recomendación de integración (skill/MCP/CLI) y rollback.
- [ ] Guía durable extraída y slug archivado.

## Prompt de continuación

```text
Estamos en BUILD mode y continuamos `agent-tooling-research` en docs/work/agent-tooling-research/.
Lee AGENTS.md, docs/README.md, docs/PROJECT_CONTEXT.md, PLAN.md, HANDOFF.md, RESEARCH.md y TRIALS.md.
Revisa git status y la rama.

Acción manual: aprueba la herramienta, el presupuesto y las cuentas secundarias del primer trial; si
no está hecho, detente.
Acción de agente: ejecuta el trial aprobado en una carpeta aislada, sin secretos ni datos personales,
registra resultados reales en TRIALS.md y propone la integración con OpenCode. No cambies la
configuración global, no publiques la rama ni instales nada fuera del alcance sin aprobación explícita.
```
