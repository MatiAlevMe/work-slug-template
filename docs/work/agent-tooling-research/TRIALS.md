# TRIALS — protocolo de prueba

> **No se ejecutó ningún trial.** Este documento define cómo probar sin contaminar el entorno, sin
> filtrar datos y con criterios de éxito/rollback. Se completa con resultados reales en una sesión
> posterior, con aprobación explícita de herramienta, presupuesto y cuentas.
>
> Cubre las siete utilidades y las tres capas de orquestación. Una capa exige gates extra: backup de
> configuración, alcance workspace, gateway apagado y rollback probado.

## Reglas

- Carpeta o repo aislado; nunca dentro de un repositorio de trabajo, un repo privado del usuario o una
  carpeta con datos reales.
- Datos sintéticos, públicos o anonimizados; nada de datos de empleadores, CV real, banco o clientes.
- Cuentas secundarias y permisos mínimos; no usar la cuenta principal de LinkedIn, GitHub o banco.
- Secretos en variables de entorno o gestor; nunca en el repo ni en capturas.
- Presupuesto de tiempo y tokens declarado antes de empezar.
- Rollback definido: desinstalar, borrar carpeta, revocar token, restaurar config.
- Registrar resultado real, no lo que se esperaba.

Reglas adicionales para capas de orquestación:

- Nunca configurar en global lo que se puede probar en workspace.
- Snapshot de la configuración del agente antes de cualquier escritura y `diff` después.
- Un gateway o servicio permanente se apaga al terminar el trial; no se deja corriendo.
- Nada de claves de pago ni cuentas principales: modelo local o gratuito, o se difiere.

## Trial 0 — baseline

Antes de probar una herramienta, medir el flujo actual:

| Métrica | Cómo se mide |
|---|---|
| Tiempo | Minutos de reloj para completar la tarea |
| Pasos manuales | Número de acciones humanas |
| Calidad | Rúbrica simple: 1–5 |
| Costo | Tokens o dinero, si aplica |
| Frustración | Nota 1–5 y causa |

## Plantilla de trial

```text
Herramienta:
Versión:
Fecha:
Responsable:
Objetivo del trial:
Datos usados (sintéticos/públicos):
Entorno (SO, carpeta, runtime):
Presupuesto (tiempo/tokens):
Criterios de éxito:
Criterios de fracaso:
Rollback:
Resultado:
Evidencia (comando, salida, enlace):
Decisión: adoptar / repetir / descartar / diferir
```

## Trials propuestos

| # | Herramienta | Tarea | Éxito | Riesgo controlado |
|---|---|---|---|---|
| 1 | OfficeCLI | Crear y editar un Excel sintético; renderizar a HTML/PNG | Documento correcto y reproducible | Copia local; sin datos reales |
| 2 | career-ops | Evaluar 3 ofertas con CV sintético | Reporte útil, sin datos reales | Carpeta aislada; sin Job Harbor |
| 3 | Agent Reach | Leer 3 fuentes públicas | Contenido correcto y trazable | Cuenta secundaria; solo lectura |
| 4 | AI Website Cloner | Clonar un sitio propio | App corre y se entiende | Sitio propio; no publicar |
| 5 | Strix | Escanear una app local | Hallazgos válidos y reproducibles | Autorización escrita; local |
| 6 | Paperclip | Evaluar instalación y un agente | Flujo entendido | Diferir hasta tener volumen |
| 7 | Hypit | Evaluar dependencias y licencia | Decisión documentada | Diferir; no es core |
| 8 | Gentle AI | Repo sintético, `--scope=workspace`, `doctor` y `sync --dry-run`; medir qué escribe y si revierte | Config aplicada sin romper `AGENTS.md` y rollback limpio | Backup, diff y alcance workspace; sin global |
| 9 | Hermes Agent | Perfil aislado, una sesión, sin gateway ni canales | Se entiende qué aporta frente a subagentes de OpenCode | Modelo local/gratuito; borrar perfil al terminar |
| 10 | OpenClaw | Conectar un OpenCode de prueba y reanudar una sesión por ACP | La sesión continúa con contexto correcto | Cuenta secundaria, allowlist, gateway local y apagado |

Presupuesto propuesto para el primer trial de la capa (Gentle AI): **90 minutos, $0** de API, sin
claves, en un repo sintético. Alternativa de bajo riesgo si se rechaza instalar Go: **trial 1
(OfficeCLI)**, que no toca la configuración del agente.

## Integración con OpenCode

| Vía | Prueba mínima | Criterio |
|---|---|---|
| Skill | Copiar `SKILL.md` a `.opencode/skills/<id>/` en un proyecto de prueba | OpenCode lo lista y lo carga |
| `.agents/skills` | Instalar el skill en `.agents/skills/` | OpenCode lo descubre sin config extra |
| MCP local | `opencode mcp add <nombre> -- <comando>` | `opencode mcp list` muestra connected |
| CLI | Ejecutar el binario desde el shell | Salida parseable y errores claros |
| Plugin | Solo si existe API de plugin | No forzar; documentar si no aplica |
| ACP | Arrancar `opencode acp` desde un cliente ACP (no en terminal suelta) | El cliente lista sesiones y completa un turno |
| Configurador | `sync --dry-run` y `doctor` antes de aplicar | Diff acotado, backup presente y rollback probado |

Referencias: https://opencode.ai/docs/skills, https://opencode.ai/docs/mcp-servers y
https://opencode.ai/docs/acp/.

## Checklist de seguridad

- [ ] La herramienta no pide credenciales de la cuenta principal.
- [ ] No se copian sesiones del navegador sin cuenta secundaria.
- [ ] Los datos son sintéticos, públicos o autorizados.
- [ ] No se escanean sistemas de terceros sin autorización escrita.
- [ ] No se publican clones de sitios de terceros.
- [ ] Los secretos están en variables de entorno.
- [ ] La configuración del agente tiene snapshot y rollback probado.
- [ ] El gateway o servicio permanente queda apagado al terminar.
- [ ] El trial se puede desinstalar y borrar por completo.
- [ ] El resultado no se commitea con rutas locales, tokens ni capturas sensibles.

## Registro de decisiones

| Fecha | Herramienta | Resultado | Decisión | Evidencia |
|---|---|---|---|---|
|  |  |  |  |  |

## Pendiente

- Aprobación de la herramienta, el presupuesto y las cuentas del primer trial.
- Ejecución del primer trial aislado.
- Decidir si se prueba alguna capa de orquestación o se difiere.
- Extracción de la guía durable al cerrar el slug.
