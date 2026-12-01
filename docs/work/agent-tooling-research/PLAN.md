# PLAN — agent-tooling-research

**Slug:** `agent-tooling-research` · **Actualizado:** `2026-11-30`
**Repos objetivo:** `MatiAlevMe/work-slug-template` (documentación genérica)
**Rama/base de integración:** `docs/agent-tooling-research` desde `main`

> Este plan define qué se investiga y cómo se verifica. **No registra avance**: el estado, la
> verificación real y la siguiente acción viven en `HANDOFF.md`; lo ya cerrado, en `CHANGELOG.md`.

## Objetivo

Documentar una evaluación reproducible de siete herramientas de IA para desarrollo agentico, verificar
su compatibilidad real con OpenCode, clasificar su riesgo/costo/valor y dejar un protocolo de prueba.
**No se instalan ni implementan herramientas en esta fase.**

## Alcance

**Dentro:**

- Matriz de las siete herramientas: repo, licencia, stars, propósito, integración y fit con OpenCode.
- Criterios de selección: gratuito, riesgo bajo/medio, valor real y compatible con OpenCode.
- Riesgos de privacidad, seguridad, licencia y dependencia.
- Protocolo de trial aislado y criterios de adopción.
- Recomendación inicial y próximos pasos.
- Research genérico: sin nombres de repos privados, empleadores, rutas locales ni configuración
  personal, porque el repo es público.

**Fuera:**

- Instalar, configurar o ejecutar las herramientas.
- Cambiar la configuración global de OpenCode.
- Probar pentesting, clonar sitios de terceros o procesar documentos confidenciales.
- Commitear claves, rutas locales, capturas con datos o config personal.
- Convertir este slug en un catálogo permanente; al cerrar, la salida durable pasa a `guides/` y
  `knowledge/`.

## Contexto que hay que leer

- Reglas: `AGENTS.md`
- Contexto: `docs/PROJECT_CONTEXT.md`
- Roadmap: `docs/ROADMAP.md`
- Mapa: `docs/README.md`
- OpenCode: https://opencode.ai/docs/
- OpenCode Skills: https://opencode.ai/docs/skills
- OpenCode MCP: https://opencode.ai/docs/mcp-servers

## Decisiones abiertas

- Qué herramientas pasan a trial real y en qué orden.
- Qué superficie de integración se usa: skill, MCP, CLI o plugin.
- Qué presupuesto de tiempo/tokens se acepta por trial.
- Si alguna herramienta se incorpora al workflow estable o solo se documenta.

## Tareas

### P1 · Verificación de repos y licencias

- **Qué:** confirmar URL, stars, licencia, lenguaje, mantenimiento y propósito de cada repo.
- **Cómo:** `RESEARCH.md` con fecha de corte y fuente.
- **Criterio de aceptación:** cada fila tiene URL y licencia verificables.
- **Verificación:** abrir el repo y el archivo de licencia; no confiar solo en el README.

### P2 · Matriz de compatibilidad con OpenCode

- **Qué:** determinar si la herramienta es skill, MCP, CLI, plugin o plataforma externa.
- **Cómo:** `RESEARCH.md`, sección OpenCode.
- **Criterio de aceptación:** cada herramienta tiene una vía de integración explícita y una limitación.
- **Verificación:** contrastar con `https://opencode.ai/docs/skills` y `/mcp-servers`.

### P3 · Riesgo, costo y valor

- **Qué:** clasificar privacidad, seguridad, licencia, dependencia, costo y valor.
- **Cómo:** `RESEARCH.md`, tabla de riesgos.
- **Criterio de aceptación:** ninguna herramienta se recomienda sin riesgo y costo declarados.
- **Verificación:** revisión cruzada con la licencia y la documentación oficial; sin nombres de repos
  privados ni empleadores en el texto público.

### P4 · Protocolo de trial

- **Qué:** definir cómo probar sin contaminar el entorno ni filtrar datos.
- **Cómo:** `TRIALS.md`.
- **Criterio de aceptación:** cada trial tiene alcance, presupuesto, éxito/fracaso y rollback.
- **Verificación:** el protocolo se puede ejecutar en una carpeta aislada, sin secretos.

### P5 · Recomendación y salida durable

- **Qué:** ordenar adopción y extraer guías genéricas.
- **Cómo:** `HANDOFF.md`; al cerrar, `docs/guides/agent-tooling-evaluation.md` y
  `docs/knowledge/opencode-integration.md`.
- **Criterio de aceptación:** una persona nueva entiende qué probar, por qué y cómo integrarlo.
- **Verificación:** enlaces internos resuelven; no hay datos personales.

## Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Stars altos no equivalen a calidad o seguridad | Adopción equivocada | Revisar licencia, mantenimiento, issues y código, no solo popularidad |
| Herramientas que copian sesiones del navegador | Privacidad y cuentas | Cuenta secundaria, permisos mínimos, datos públicos |
| Pentesting o clonado de sitios de terceros | Legal y ético | Solo activos propios o con autorización escrita |
| Licencias con condiciones | Uso comercial o publicación | Leer LICENSE; descartar si no es clara |
| Dependencias pesadas o de pago | Costo y mantenimiento | Trial con presupuesto y rollback |
| El slug público acumula config personal | Privacidad | Sin rutas, claves, capturas ni datos de usuario |

## Registro

La bitácora de lo ejecutado y sus fechas vive en `CHANGELOG.md`. Este plan no acumula historia.
