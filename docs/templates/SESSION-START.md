# SESSION-START — prompts para abrir una sesión

## Retomar el trabajo activo

```text
Estamos en BUILD mode y continuamos `<PROJECT_NAME>` en `docs/work/<SLUG>/`.

Lee `AGENTS.md`, `docs/PROJECT_CONTEXT.md`, `docs/ROADMAP.md`, `docs/README.md`,
`docs/work/<SLUG>/PLAN.md` y `docs/work/<SLUG>/HANDOFF.md`. Revisa `git status`, `git branch -vv` y
los últimos commits.

No modifiques archivos todavía. Contrasta el handoff con los archivos y con Git. Si coincide, ejecuta
la siguiente acción única; si no, explica la diferencia antes de actuar.
```

## Planificar un slug nuevo

```text
Estamos en PLAN mode. Vamos a definir `docs/work/<SLUG>/PLAN.md` para `<PROJECT_NAME>`.

Lee `AGENTS.md`, `docs/PROJECT_CONTEXT.md`, `docs/ROADMAP.md` y `docs/README.md`.
Propón objetivo, alcance, fuera de alcance, decisiones abiertas, tareas verificables y riesgos.
No modifiques archivos todavía.
```

## Documentar requerimientos en borrador

```text
Estamos en PLAN mode. Tengo un backlog de requerimientos en borrador que puede tocar varios repositorios.
Lee AGENTS.md, docs/README.md, docs/PROJECT_CONTEXT.md, docs/ROADMAP.md y el backlog o notas que indique.
No implementes nada ni modifiques archivos todavía.

1. Clasifica cada requerimiento por repositorio, dominio, tipo, urgencia, sensibilidad y dependencias.
2. Propón un slug por repositorio afectado. En una misma sesión y repositorio solo uno queda activo con
   HANDOFF; los demás se capturan como dependencias o en un REQUIREMENTS.md del slug primario. Cada
   repositorio puede tener su propio HANDOFF cuando se trabaje en una sesión distinta.
3. Para cada slug, define objetivo, alcance, fuera de alcance, tareas verificables, criterios de
   aceptación, riesgos y puertas de aprobación.
4. Detecta decisiones con más de un camino y pregúntalas con question, una por decisión.
5. Si autorizo escribir, crea solo PLAN.md, HANDOFF.md y los documentos del slug que correspondan; no
   toques datos sensibles, repos públicos, remotos ni publiques nada.
6. Registra en el HANDOFF la siguiente acción única y el orden entre repositorios.
```

## Implementar una unidad

```text
Estamos en BUILD mode. Implementa una sola unidad verificable de `docs/work/<SLUG>/PLAN.md`.
Antes de empezar, lee el plan y el handoff. Al terminar, ejecuta la verificación real, actualiza el
handoff y no publiques sin autorización.
```

## Trabajo puntual sin slug

```text
Estamos en BUILD mode. Este encargo no necesita `docs/work/<SLUG>/`: es un cambio acotado de
documentación o configuración. Lee `AGENTS.md`, `docs/README.md` y los archivos afectados; revisa
`git status` y la rama. Trabaja en una rama local `chore/<tema>`, con commits atómicos y verificación
real. No crees `PLAN.md` ni `HANDOFF.md`. Si el alcance crece, detente y propone un slug. No publiques
sin autorización.
```

## Revisar un lote

```text
Estamos en PLAN mode. Revisa el lote de `<BRANCH>` contra `main`.
Contrasta la documentación con los archivos y con Git; clasifica hallazgos por severidad.
No modifiques archivos. Al terminar, pide aprobación explícita.
```

## Empezar un proyecto desde la plantilla

```text
Vamos a adaptar esta plantilla a `<PROJECT_NAME>`.
Sigue `ADOPTING.md`, reemplaza los placeholders y borra los módulos que no se usen.
No publiques ni cambies la configuración global de Git sin autorización.
```
