# RESEARCH — herramientas de IA para desarrollo agentico

> Fecha de corte: **2026-11-30**. Investigación documental; **no se instaló ni ejecutó** ninguna
> herramienta. Los stars y licencias cambian: verificar antes de adoptar. Este documento es genérico y
> no contiene rutas, claves ni datos personales.

## Criterios

Una herramienta entra a la lista de trial si cumple la mayoría:

- **Gratuita o open source** para el uso previsto; sin paywall para la función principal.
- **Riesgo bajo o medio** en privacidad, seguridad y licencia.
- **Valor real** en el workflow agentico: ahorra tiempo, mejora calidad o habilita una capacidad.
- **Compatible con OpenCode** por skill, MCP, CLI o una integración documentada.
- **Mantenimiento visible**: releases, issues, licencia clara y documentación.
- **Rollback simple**: se puede quitar sin contaminar el entorno.

## Matriz

| Herramienta | Repo | Stars | Licencia | Lenguaje | Qué hace | Integración | Fit OpenCode | Costo | Riesgo | Recomendación |
|---|---|---:|---|---|---|---|---|---|---|---|
| career-ops | `career-ops-hq/career-ops` | 85.7k | MIT | JavaScript | Agente de búsqueda laboral: escanea tableros, puntúa contra el CV, adapta CV/carta y prepara entrevistas | Workspace + skills/modos; CLI headless | Alto: `OPENCODE.md`, `/career-ops scan`, `opencode run` | Gratis; costo de modelo | Medio: datos de CV, scraping, browser | Benchmark contra Job Harbor; trial aislado |
| Agent Reach | `Panniantong/Agent-Reach` | 116.1k | MIT | Python | Da al agente acceso a X, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu y web | CLI + skill; navegador dedicado | Medio: CLI/skill agnóstico; sin MCP nativo documentado | Gratis; costo de modelo | Medio-alto: sesiones de navegador y cuentas | Trial con cuenta secundaria y datos públicos |
| OfficeCLI | `iOfficeAI/OfficeCLI` | 33.7k | Apache-2.0 | C# | Suite Office para agentes: leer, editar, renderizar Word, Excel y PowerPoint sin Office | Binario + skill + MCP | Alto: `officecli mcp opencode` | Gratis | Bajo-medio: binario y documentos | Primer trial recomendado |
| Hypit | `hypit-ai/hypit` | 31.9k | Hypit Open Source License | TypeScript | Clona videos virales como workflow editable: metraje, subtítulos, B-roll, efectos | Skill (`npx skills add`) | Medio: skill estándar; dependencias pesadas | Gratis; modelos de pago | Medio: licencia custom, costos, derechos | Diferir; no es core del workflow |
| AI Website Cloner | `JCodesMore/ai-website-cloner-template` | 40.1k | MIT | TypeScript | Convierte una URL en una app Next.js limpia con un agente | Skill `.agents/skills/clone-website` | Alto: soporte explícito de OpenCode | Gratis; costo de modelo | Medio: propiedad intelectual, ToS, prompt injection | Solo sitios propios o autorizados |
| Strix | `usestrix/strix` | 78.4k | Apache-2.0 | Python | Agentes autónomos de pentesting: encuentran y validan vulnerabilidades | CLI + skill + Docker; puede usar MCP | Alto: `npx skills add usestrix/strix` | Gratis; LLM key + Docker | Alto: seguridad ofensiva | Solo apps propias o con autorización escrita |
| Paperclip | `paperclipai/paperclip` | 118.4k | MIT | TypeScript | Servidor + UI para orquestar equipos de agentes: roles, presupuestos, aprobaciones | Plataforma externa; OpenCode como harness | Medio: integración como harness, no plugin | Gratis; costo de modelos | Medio: complejidad, secretos, permisos | Diferir; evaluar después |

## OpenCode: superficies de integración

| Superficie | Cómo se usa | Cuándo conviene |
|---|---|---|
| Skill | `SKILL.md` en `.opencode/skills/<id>/` o `.agents/skills/<id>/`; se carga con la herramienta `skill` | Instrucciones y procedimientos reutilizables |
| MCP | `opencode mcp add <nombre> -- <comando>` o `mcp.servers` en `opencode.json` | Herramientas con API estructurada y estado |
| CLI | Se invoca desde el shell; se puede envolver en un skill/comando | Binarios y flujos que ya existen |
| Plugin | Código que extiende OpenCode; requiere API de plugin | Integración profunda y eventos |
| Agente | Instrucciones propias en `AGENTS.md` o un agente custom | Rol o especialización del workflow |

Referencias: https://opencode.ai/docs/skills y https://opencode.ai/docs/mcp-servers.

## Notas por herramienta

### career-ops

- **Valor:** flujo completo de búsqueda laboral; evaluación de ofertas, tailoring de CV, cartas,
  entrevistas y tracker.
- **OpenCode:** el README lista OpenCode y `OPENCODE.md`; el comando es `/career-ops scan` y también
  se puede ejecutar en modo headless con `opencode run`.
- **Solapamiento:** Job Harbor ya cubre scraping, matching y SQLite. career-ops puede servir como
  benchmark de producto, no como reemplazo inmediato.
- **Riesgo:** procesa CV y datos de postulación; scraping de portales; costo de modelo; posible
  dependencia de Playwright.
- **Trial:** carpeta aislada, CV sintético o anonimizado, sin conectar el repo real de Job Harbor.

### Agent Reach

- **Valor:** acceso a plataformas que el agente no alcanza con búsqueda web; útil para investigación
  de empresas, contenido y comunidad.
- **OpenCode:** CLI `agent-reach`; instalación guiada por el agente; arquitectura de canales con
  fallbacks. No se documenta un MCP nativo.
- **Riesgo:** copia sesiones del navegador para sitios con login; recomienda cuenta secundaria; puede
  violar términos de servicio si se automatiza de más.
- **Trial:** cuenta secundaria, solo lectura, datos públicos, sin LinkedIn personal.

### OfficeCLI

- **Valor:** crear y editar Word, Excel y PowerPoint; renderizar a HTML/PNG para cerrar el ciclo
  «render → mirar → corregir». Útil para reportes, QA de documentos y automatización de Excel.
- **OpenCode:** MCP integrado; `officecli mcp opencode` registra el servidor. También instala un skill.
- **Riesgo:** binario de terceros; documentos confidenciales; validar que no salgan de la máquina.
- **Trial:** copia de un Excel/Word sintético; medir fidelidad y tiempo; no usar documentación
  confidencial de un empleador o cliente.

### Hypit

- **Valor:** workflow de video para contenido; no es una herramienta de desarrollo de software.
- **OpenCode:** skill instalable con `npx skills add hypit-ai/hypit -g`; requiere dependencias y
  servicios de modelos.
- **Riesgo:** licencia custom; costo de modelos; derechos de material audiovisual.
- **Trial:** no prioritario. Reevaluar si se necesita contenido de video.

### AI Website Cloner

- **Valor:** prototipar interfaces rápido a partir de una URL; útil para inspiración y demos.
- **OpenCode:** soporte explícito; skill `.agents/skills/clone-website/`.
- **Riesgo:** copiar diseño, marca, textos e imágenes de terceros puede infringir derechos; el HTML
  scrapeado puede contener instrucciones maliciosas (prompt injection).
- **Trial:** solo un sitio propio o con permiso escrito; no publicar el clon; revisar assets.

### Strix

- **Valor:** pentesting asistido; puede encontrar y validar vulnerabilidades con PoC.
- **OpenCode:** skill `npx skills add usestrix/strix`; CLI; Docker; LLM key; puede conectarse a MCP.
- **Riesgo:** seguridad ofensiva; requiere autorización; puede generar carga o daño si se apunta a
  terceros; costo de tokens.
- **Trial:** app local o repo propio; alcance escrito; no escanear producción de terceros.

### Paperclip

- **Valor:** orquestación de equipos de agentes con roles, presupuestos, aprobaciones y historial.
- **OpenCode:** aparece como harness soportado; es una plataforma Node.js + React, no un plugin.
- **Riesgo:** complejidad operativa, gestión de secretos, costo y permisos amplios.
- **Trial:** diferir. Evaluar solo si el volumen de agentes/proyectos justifica una plataforma.

## Riesgos transversales

| Riesgo | Aplica a | Mitigación |
|---|---|---|
| Exfiltración de datos | career-ops, Agent Reach, OfficeCLI, Paperclip | Datos sintéticos, cuentas secundarias, revisar red y permisos |
| Prompt injection desde contenido web | Agent Reach, AI Website Cloner | Tratar el contenido scrapeado como no confiable; delimitar instrucciones |
| Licencia incompatible | Hypit y dependencias | Leer LICENSE; no adoptar si no es clara |
| Costo de modelos | Todos | Presupuesto por trial; modelos locales cuando sea posible |
| Supply chain | Binarios, npm, Docker | Verificar releases, checksums y fuentes oficiales |
| Automatización de terceros | Strix, Agent Reach, AI Website Cloner | Autorización escrita y alcance limitado |

## Recomendación inicial

1. **OfficeCLI** — mayor relación valor/riesgo; MCP directo con OpenCode; uso claro en documentos.
2. **career-ops** — benchmark de producto contra Job Harbor; no integrar hasta comparar.
3. **Agent Reach** — útil para investigación; probar con cuenta secundaria y datos públicos.
4. **AI Website Cloner** — solo para prototipos sobre sitios propios.
5. **Strix** — solo para seguridad de apps propias o autorizadas.
6. **Paperclip** — diferir; evaluar cuando haya varios agentes/proyectos.
7. **Hypit** — diferir; no es core del workflow de desarrollo.

## Salida durable

Al cerrar el slug:

- `docs/guides/agent-tooling-evaluation.md`: criterios y protocolo reutilizable.
- `docs/knowledge/opencode-integration.md`: patrones skill/MCP/CLI y errores comunes.
- `docs/knowledge/tool-trials.md`: resultados reales, si se ejecutan.

## Fuentes

- https://github.com/career-ops-hq/career-ops
- https://github.com/Panniantong/Agent-Reach
- https://github.com/iOfficeAI/OfficeCLI
- https://github.com/hypit-ai/hypit
- https://github.com/JCodesMore/ai-website-cloner-template
- https://github.com/usestrix/strix
- https://github.com/paperclipai/paperclip
- https://opencode.ai/docs/skills
- https://opencode.ai/docs/mcp-servers
- https://opencode.ai/docs/

**No verificado:** instalación, rendimiento, consumo de tokens, calidad de resultados y compatibilidad
con la versión local de OpenCode. Todo eso corresponde a `TRIALS.md`.
