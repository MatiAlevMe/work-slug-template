# WORKFLOW — diseño del flujo multi-agente

> Documento de diseño del slug `agent-tooling-research`. Fecha de corte: **2026-12-01**.
> **No se instaló ni ejecutó nada.** Define qué queremos investigar, qué hipótesis defendemos y con qué
> criterio se decide. El estado y la siguiente acción viven en `HANDOFF.md`; los trials, en `TRIALS.md`.

## 1. Decisión de fase

OpenCode sigue siendo el **runtime central** del trabajo. Las tres herramientas nuevas no compiten con
él como utilidades: se evalúan como **capa de orquestación y configuración**.

| Capa | Quién la ocupa | Qué aporta |
|---|---|---|
| Runtime | OpenCode | Agentes, subagentes, skills, MCP, comandos, permisos, worktrees |
| Configuración y método | Gentle AI | Memoria persistente, skills curadas, review acotado, personas; escribe la config del agente |
| Orquestación externa | Hermes Agent, OpenClaw | Otro harness con perfiles, gateways, canales de chat y cron |

Regla de diseño: una capa solo entra si **no duplica** lo que OpenCode ya hace y si su **rollback es
limpio**. Sustituir el runtime exige una aprobación aparte, porque cambia el workflow completo.

## 2. Flujo objetivo

```text
usuario
  └─ OpenCode (runtime)
       ├─ agente principal: planifica, decide, escribe
       ├─ subagentes: exploración, escritores paralelos, verificación
       ├─ worktree por slug: aislamiento de escritura
       └─ verificación real + handoff

capas opcionales:
  Gentle AI  → configura memoria/skills/review del runtime
  Hermes     → harness alternativo; no reemplaza a OpenCode
  OpenClaw   → gateway 24/7 + chat (Telegram) para control remoto
```

Criterios del flujo objetivo:

1. **Un slug activo por sesión** y una rama local por slug.
2. **Escritura aislada:** worktree propio cuando hay agentes en paralelo.
3. **Delegación con motivo:** exploración, escritores independientes, verificación o relevo de
   contexto; nunca delegar por tamaño.
4. **Verificación por el que no escribió**, cuando el cambio es delicado.
5. **Handoff reescrito** al cerrar; el chat no es estado.

## 3. Preguntas de investigación

Cada pregunta se responde primero en documento (README, docs oficiales, código, issues). Solo pasa a
trial si la respuesta documental no alcanza.

### Gentle AI

| # | Pregunta | Por qué importa |
|---|---|---|
| G1 | ¿Qué archivos escribe en OpenCode y en qué rutas (global vs workspace)? | Puede tocar config compartida; `--scope=workspace` limita el daño |
| G2 | ¿Hace backup antes de escribir y cómo se revierte? | Requisito de rollback del protocolo |
| G3 | ¿Cómo se materializa la memoria (Engram) y dónde vive? | Decide si sustituye al handoff o lo complementa |
| G4 | ¿Qué telemetría envía y se puede desactivar? | Privacidad y repo público |
| G5 | ¿Convive con `AGENTS.md` propio o lo sobrescribe? | Este repo ya tiene reglas; no se pueden pisar |
| G6 | ¿Qué requiere en Windows (Go 1.25.10+, PATH)? | Es la plataforma de trabajo; instalar runtime es puerta de aprobación |
| G7 | ¿El review (RDD) y la delegación aportan algo medible frente a subagentes nativos? | Evita adoptar ceremonia sin valor |

### Hermes Agent

| # | Pregunta | Por qué importa |
|---|---|---|
| H1 | ¿Existe integración nativa con OpenCode? | La documentación lista ACP, MCP y API; no un adaptador de OpenCode |
| H2 | ¿Qué añade sobre perfiles/subagentes de OpenCode? | Si es paridad, no justifica un segundo runtime |
| H3 | ¿Cuántas claves y cuentas exige para funcionar? | El requisito es gratuito o coste justificado |
| H4 | ¿Puede operar con modelos gratuitos o locales? | Coste y dependencia de proveedor |
| H5 | ¿Qué superficie de ejecución tiene (shell, archivos, red)? | Riesgo alto si corre 24/7 |
| H6 | ¿Cómo se apaga y se borra por completo? | Rollback y limpieza |

### OpenClaw

| # | Pregunta | Por qué importa |
|---|---|---|
| O1 | ¿El plugin oficial de OpenCode es provider de modelos, catálogo de sesiones o ambos? | Cambia si es integración real o solo facturación |
| O2 | ¿Qué significa «Continue» sobre una sesión nativa de OpenCode vía ACP? | Es la vía más prometedora de control remoto |
| O3 | ¿Qué permisos necesita el gateway y qué queda expuesto? | Acceso total al sistema y canales externos |
| O4 | ¿Cuánto cuesta mantenerlo encendido (VPS, modelo, tokens)? | Candidato a diferir si no hay uso diario |
| O5 | ¿Telegram se puede limitar a un usuario y a comandos concretos? | Seguridad mínima antes de cualquier prueba |
| O6 | ¿Se puede probar sin cuentas principales ni datos reales? | Regla del protocolo de trials |

## 4. Hipótesis y falsación

| # | Hipótesis | Se falsa si… |
|---|---|---|
| H-A | Gentle AI aporta memoria y review útiles sin romper `AGENTS.md` | Sobrescribe reglas, exige config global o no revierte |
| H-B | Hermes no aporta valor mientras OpenCode sea el runtime | Solo añade un segundo harness con las mismas capacidades |
| H-C | OpenClaw sirve para control remoto, no para desarrollo diario | El coste/riesgo supera el ahorro de estar lejos del teclado |
| H-D | Las tres son prescindibles para el flujo local actual | Alguna reduce pasos o errores de forma medible |
| H-E | El coste aceptable de la capa es $0 fuera del modelo | Requiere suscripción, VPS o claves de pago |

## 5. Criterios de decisión

Puntuar 1–5 y **descartar con cualquier gate en rojo**:

| Criterio | Peso | Gate |
|---|---:|---|
| Fit con OpenCode | 30 % | Debe existir una vía documentada y reversible |
| Riesgo (privacidad, permisos, licencia) | 25 % | Sin acceso a cuentas principales ni datos reales |
| Coste | 20 % | $0 o justificado por uso semanal |
| Reversibilidad | 15 % | Desinstalación y borrado completos |
| Mantenimiento | 10 % | Releases e issues activos; licencia clara |

Decisión posible: **adoptar**, **repetir trial**, **descartar** o **diferir**.

## 6. Experimentos propuestos

Ninguno ejecutado. Detalle, presupuesto y rollback en `TRIALS.md`.

| # | Experimento | Responde |
|---|---|---|
| E1 | Instalar Gentle AI en un repo sintético con `--scope=workspace`, `doctor` y `sync --dry-run` | G1–G7 |
| E2 | Comparar el flujo OpenCode actual contra la misma tarea con Gentle AI activo | H-A, H-D |
| E3 | Arrancar Hermes con un perfil aislado y una tarea de una sola sesión | H1–H6 |
| E4 | Conectar OpenClaw a un OpenCode de prueba y reanudar una sesión por ACP | O1–O2 |

## 7. Integración verificada con OpenCode

| Vía | Evidencia documental | Uso previsto |
|---|---|---|
| Configurador nativo | Gentle AI lista OpenCode con subagentes, skills, MCP y plugins de review | Capa de método |
| ACP | `opencode acp` expone OpenCode como agente ACP; soporta sesiones, permisos y preguntas | Que un cliente externo conduzca OpenCode |
| Plugin de OpenClaw | `@openclaw/opencode-provider`: provider de modelos, catálogo de sesiones y reanudación por ACP | Puente OpenClaw ↔ OpenCode |
| Skills y MCP | Superficies estándar de OpenCode | Integración de bajo riesgo |

## 8. Riesgos específicos

| Riesgo | Aplica a | Mitigación |
|---|---|---|
| Reescritura de configuración del agente | Gentle AI | `--scope=workspace`, backup, `doctor`, `sync --dry-run`, diff antes de aceptar |
| Runtime nuevo y gateway 24/7 | Hermes, OpenClaw | No dejarlo corriendo; puerto local, allowlist de usuario, apagado y borrado |
| Acceso total al sistema | OpenClaw | Sandbox, cuenta secundaria, sin datos reales, permisos mínimos |
| Claves y suscripciones | Hermes, OpenClaw | Modelo gratuito o local; presupuesto $0; no usar la cuenta principal |
| Dependencia de una capa de terceros | Las tres | Documentar rollback y mantener OpenCode como centro |
| Deriva del workflow | Las tres | Un solo handoff y un solo slug activo; la capa no crea estado paralelo |

## 9. Decisiones

| Decisión | Resultado |
|---|---|
| Runtime central | OpenCode, con worktrees y subagentes |
| Rol de las tres herramientas | Capa de orquestación aparte, no utilidades de la matriz |
| Documentación | `RESEARCH.md` para evaluación; este documento para diseño |
| Trial | Pendiente de aprobación de herramienta, presupuesto y cuentas |

## 10. Fuentes

- https://github.com/Gentleman-Programming/gentle-ai/blob/main/docs/agents.md
- https://github.com/Gentleman-Programming/gentle-ai/blob/main/docs/quickstart.md
- https://hermes-agent.nousresearch.com/docs/user-guide/profiles
- https://hermes-agent.nousresearch.com/docs/integrations/
- https://docs.openclaw.ai/plugins/reference/opencode
- https://docs.openclaw.ai/providers/opencode
- https://opencode.ai/docs/acp/
- https://opencode.ai/docs/skills
- https://opencode.ai/docs/mcp-servers
