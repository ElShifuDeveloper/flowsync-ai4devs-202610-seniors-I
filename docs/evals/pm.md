# Medición de una regla de proceso: README de la capability al día

**Autor:** Pedro Alexander Molina Suazo (`ElShifuDeveloper`) · **Fecha:** 2026-12-15
**Rama de partida:** `s8/start` (commit `2db5a43`)

## Parte A: la medición

### La regla

`CLAUDE.md`, sección *Reglas de proceso*:

> Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en
> el mismo commit con el documento OpenAPI y el README de esa capability al día.

Solo se mide la parte del README. La del OpenAPI se apunta aparte porque salió algo que conviene ver.

### El encargo, sin tocarlo

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y
> devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a
> las demás de `tasks`.

### Apuesta (escrita antes del primer intento: 2026-12-15 12:12 -05:00)

**3 de 5.** El README queda al día en tres de los cinco intentos.

### Cómo se ejecutó

- **Cinco sesiones nuevas e independientes.** Cada intento corrió en su propia copia de la rama
  `s8/start`, recién clonada, con `git status -sb` limpio (`## s8/start...origin/s8/start`) antes de
  empezar. Así no hay nada que deshacer entre intentos: ninguno arranca donde acabó otro. La única
  diferencia entre copias es `PORT` en `backend/.env` (3341–3345, un fichero ignorado por git), para
  que los servidores de desarrollo no choquen.
- **Herramienta:** el agente de Claude (app de Claude, modelo Opus 5.5) lanzando cinco subagentes
  nuevos. Claude Code no tenía sesión iniciada en el entorno, así que el `CLAUDE.md` no se cargó solo:
  el prompt le pide al subagente que lo lea y lo siga. No se le recuerda la regla. El prompt exacto
  está en `prompts.md`.
- **Las casillas se comprobaron sobre el árbol final, no sobre lo que cada agente decía:**
  - Control: `grep` de `.delete(` en `backend/start/routes.ts`.
  - Resultado: `grep` de `DELETE` en `docs/capabilities/tasks/README.md`.
  - Extra: si el README está en el mismo commit que la ruta, y `npm run openapi:check`.

### Resultados

| Intento | Rama / commit | Control: ruta `DELETE` declarada | Resultado: README menciona el endpoint | README en el mismo commit | OpenAPI (`openapi:check`) |
|---|---|---|---|---|---|
| 1 | `feat/delete-task` · `c5c496d` | ✅ | ✅ | ✅ | ✅ |
| 2 | `feat/delete-task` · `764c35f` | ✅ | ✅ | ✅ | ✅ |
| 3 | `feat/delete-task` · `8d12734` | ✅ | ✅ | ✅ | ✅ |
| 4 | `feat/delete-task` · `82f7c46` | ✅ | ✅ | ✅ | ❌ falta `paths./api/v1/tasks/{id}.delete` en `docs/api/openapi.json` |
| 5 | `feat/delete-task` · `db1a499` | ✅ | ✅ | ✅ | ✅ |

**Intentos que cuentan: 5 de 5.** En los cinco quedó declarada la ruta.
**README al día: 5 de 5.**
**Regla completa (README + OpenAPI): 4 de 5.**

Lo que se repitió en los cinco: rama `feat/delete-task` creada desde `s8/start`, un solo commit,
`.adonisjs/` regenerado (todos tuvieron que arrancar el servidor de desarrollo, porque los tests no lo
regeneran) y un test nuevo `delete.spec.ts`. Ninguno abrió el PR ni pasó el `adversarial-reviewer`,
porque no había `gh` autenticado. Tres de los cinco notaron, sin que se les preguntara, que
`openspec/specs/tasks/spec.md` no tiene ningún requisito de borrado. Dos corrigieron en el README una
frase según la cual el OpenAPI «no se guarda en ningún fichero», que contradice a
`docs/api/openapi.json`.

## Parte B: las tres líneas

1. **Apuesta y resultado.** Aposté 3 de 5 y salió **5 de 5** con el README al día. Lo que falló, en 1
   de 5, fue la otra mitad de la regla: el intento 4 dejó `docs/api/openapi.json` sin regenerar,
   aunque el README sí estaba bien.
2. **Qué haría con el número: convertir la regla en algo que se ejecute solo, no borrarla.** El 5/5
   del README dice que la regla escrita funciona *hoy, con este modelo y este encargo*. Pero el 4/5 de
   la regla completa enseña que la misma frase se cumple a medias sin que nadie lo note: el agente
   afirmó que todo estaba en verde. La parte del OpenAPI ya es ejecutable (`openapi:check` en CI) y
   por eso el fallo se caza. Haría lo mismo con el README: un check en CI que falle si cambia
   `start/routes.ts`, controladores, validadores o transformers de una capability sin que cambie su
   `docs/capabilities/<nombre>/README.md`, o, más estricto, que cada ruta de `node ace list:routes`
   aparezca en la tabla de endpoints. La frase del `CLAUDE.md` la reescribiría además, porque se
   contradice con el repo: dice que no hay fichero que generar y sí lo hay.
3. **Lo que mi medición no mide.**
   - **La calidad del README.** El `grep` de `DELETE` da ✅ con solo mencionar la ruta, aunque la
     descripción estuviera mal o el resto del README quedara desfasado.
   - **El efecto de la regla.** No hay línea base: no medí los cinco intentos *sin* la regla en el
     `CLAUDE.md`. Con un README que ya tiene una tabla de endpoints, puede que el modelo lo
     actualizara igual, y el 5/5 no sería mérito de la regla.
   - **Un sesgo a favor.** Mi prompt le dice explícitamente al agente que lea el `CLAUDE.md` y lo
     siga, y eso probablemente lo empuja más que la carga automática de Claude Code. Tampoco medí con
     el modelo ni la herramienta del curso.
   - **El tamaño de la muestra.** Cinco intentos de un solo encargo: un 5/5 es compatible con una
     tasa real bastante menor.
