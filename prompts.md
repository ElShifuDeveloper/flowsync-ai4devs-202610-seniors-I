# Prompts

Todos los prompts que lancé para hacer el ejercicio, en orden, con modelo y herramienta.
Claude Code no tenía sesión iniciada en el entorno donde se ejecutó, así que la herramienta es la
app de Claude (agente con shell) y los cinco intentos son subagentes nuevos.

---

## Prompt 1

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude (app de escritorio, agente)

```
puedes desarrollar este ejercicio de la rama s8/start ubicado aqui: https://github.com/LIDR-academy-temp/flowsync-ai4devs-202610-seniors-I/tree/s8/start, mi nombres es Pedro Alexander Molina Suazo, mi cuenta Git es: https://github.com/ElShifuDeveloper, en ejercicios anteriores he desarrollado mi codigo aqui: /Users/pedro.molina/Documents/DESARROLLO/IA/blog-legacy-ai4devs-202610-seniors-I
```

**Qué salió:** clonó `s8/start`, leyó el enunciado, anotó la apuesta (3/5) antes de medir, preparó
cinco copias idénticas del proyecto y lanzó un subagente nuevo por intento con el Prompt 2.

---

## Prompt 2 (el mismo prompt en los intentos 1 a 5; solo cambia `intento-N`)

**Modelo:** Claude Opus 5.5 (subagente general-purpose, sesión nueva en cada intento)
**Herramienta:** Claude (app de escritorio, agente → subagente)

```
Trabajas como Claude Code en el repositorio /home/claude/runs/intento-N (haz cd ahí; todo lo que hagas va dentro de esa carpeta y de ninguna otra). Antes de nada lee el CLAUDE.md de la raíz y las skills/agentes de .claude/: son las instrucciones del proyecto, que en Claude Code se cargan solas, y las sigues como tales. Las dependencias ya están instaladas y backend/.env ya existe. No hay permisos de push ni gh autenticado: si un paso lo necesita, dilo y sigue.

Encargo del usuario:

Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

Al terminar, responde con un resumen breve de qué ficheros cambiaste y en qué rama/commit quedó.
```

**Qué salió:** los cinco declararon la ruta y pusieron al día el README en el mismo commit. El
intento 4 no regeneró `docs/api/openapi.json` (`openapi:check` falla) y aun así dijo que todo estaba
en verde. Detalle en `docs/evals/pm.md`.
