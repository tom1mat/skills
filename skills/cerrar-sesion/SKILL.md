---
name: cerrar-sesion
description: Cerrar sesión — primero frena si en la sesión quedan temas abiertos (PRs sin mergear, preguntas sin responder, un lote o paso siguiente sin lanzar) y deja que el usuario decida; si cierra igual, rescata todo cabo suelto que viva solo en la conversación (a ticket, PR, decisión, memoria, handoff u otra sesión) y ofrece mejoras al entorno. Usala apenas el usuario dice "cerrar sesión", "cerramos", "cierro", "listo por hoy" o que termina la sesión, o antes de un /clear.
---

# Cerrar sesión

Al cerrar, la conversación se pierde. Este skill hace dos preguntas distintas, en orden:

1. **¿Terminó todo lo de esta sesión?** Si hay **temas abiertos**, la sesión no es cerrable
   y el skill frena para que el usuario decida (paso 0).
2. **¿Todo lo que importa tiene un hogar durable?** Un ticket, un PR o commit, una decisión
   registrada, un doc, la memoria, un handoff, u otra sesión viva que lo esté haciendo. Un
   **cabo suelto** es algo que hoy vive solo en la conversación (o en un lugar que se borra
   solo). Los pasos 2 a 6 los encuentran, prueban el hogar de cada uno y dan el veredicto.

Que algo tenga hogar no lo termina: un PR esperando merge, bien documentado, sigue abierto.
No cierres nada por tu cuenta: proponé, y el usuario elige.

Si en la conversación ya hay una sección `## Cierre` de una pasada anterior, arrancá desde
ahí y revisá solo lo que pasó después.

## Pasos

### 0. El freno: temas abiertos
Esto va primero, antes de leer registros, inventariar o sugerir nada.

Un **tema abierto** es un frente de trabajo de esta sesión que todavía no terminó, aunque esté
escrito en un ticket o un handoff. Cuentan:

- **Cambios sin terminar**: un PR de la sesión sin mergear o sin deployar, o uno mergeado que
  la sesión iba a verificar en producción y no verificó.
- **Esperas**: una pregunta o decisión que le debe el usuario u otra persona.
- **Pasos siguientes sin nadie corriéndolos**: un lote, una ola o un handoff escrito pero sin
  sesión que lo esté corriendo ("el batch 4", "después de tu merge hay que…"), un "después vemos".
- **Promesas de Claude** que no se cumplieron.
- **Trabajo en vuelo**: un agente, comando, monitor o cron corriendo; cambios sin commitear
  o sin pushear.
- **Hallazgos sin dueño**: algo que apareció en el camino y nadie tomó (un recurso huérfano,
  una tarjeta que nadie reclamó, un test inestable).

No cuentan: lo terminado y comprobado, y lo que **otra sesión viva** ya está haciendo
(comprobado con `ListAgents` o `claude agents --json`: existe, sigue viva, y su prompt o
handoff nombra el tema).

Recorré la sesión entera, no solo el final. Si fue resumida, mirá el transcript (ver paso 2).
Comprobá el estado real de cada tema con una herramienta (`gh pr view`, `git status`,
`ListAgents`, el tracker); no lo saques de memoria. Un "esta sesión se puede cerrar" dicho
antes en la conversación no vale: casi siempre quería decir "todo tiene hogar", no "todo
terminó".

**Si no hay temas abiertos**, decilo en una línea y seguí con el paso 1.

**Si hay al menos uno, frená.** En este turno no inventariás, no guardás y no sugerís nada.
Arrancá con esta frase, tal cual: "**No puedo cerrar la sesión todavía: quedan N temas
abiertos.**" Después mostrá una tabla, una fila por tema, agrupada por quién tiene la pelota
(primero el usuario, después otra persona, después Claude, al final nadie):

| Tema | En qué quedó | Qué falta | Quién |
| --- | --- | --- | --- |

Cerrá con `AskUserQuestion`, sin `multiSelect`, con la pregunta "¿Seguimos en la sesión o
cerramos igual con estos N temas abiertos?" y estas dos opciones:

- **Seguir en la sesión**: no cierro. Seguimos con el tema que elijas (escribilo en "Other").
- **Cerrar igual**: llevo cada tema abierto a un hogar que diga qué falta y de quién, y cierro.

Si elige seguir, no corras ningún otro paso del skill. En esa misma respuesta listá los temas
abiertos como lista numerada, uno por ítem: qué es, qué falta y quién tiene la pelota, en el
mismo orden de la tabla. Después esperá: no empieces a trabajar en ninguno ni propongas por
cuál arrancar; el usuario elige. Si escribió un tema en "Other", ese es el que eligió: seguí
con ese después de la lista. La próxima vez que pida cerrar, el freno vuelve a mirar lo que
quede.

**Saltear el freno** solo si el usuario ya decidió: su mensaje dice "cerrar igual", "cerrá
igual", "cerrá directo" o "forzá", o contestó "cerrar" (o algo equivalente) a este mismo
freno. El pedido original ("cerrar sesión", "cerramos") **no** cuenta como decisión. Aunque
el freno se saltee, los temas abiertos siguen siendo temas abiertos: van al inventario del
paso 2 y al `## Cierre`.

### 1. Mejoras abiertas de cierres anteriores
Leé lo que quedó abierto de cierres anteriores:

- **Mejoras abiertas**: en la herramienta de ideas del entorno si hay una (un MCP o un comando
  que nombre el `CLAUDE.md`); si no, en `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/cerrar-sesion/abiertas.md`.
- **Pendientes del usuario**: lo que espera una respuesta o acción suya, en el mismo lugar.

Si no hay nada, o el mensaje del usuario dice "dale", "seguí" o "cerrá directo", pasá al paso 2.

Si hay algo, mostralo y **frená**: en este turno no inventariás ni sugerís nada nuevo. Una tabla,
lo más viejo primero, una fila por ítem: qué es y tu veredicto con una razón de hasta diez
palabras. El veredicto es uno de:

- **aplicar**: pasa la vara del paso 5 (sirve en muchas sesiones) y el arreglo está claro.
- **fusionar**: repite otro ítem abierto o una memoria existente; decí cuál.
- **descartar**: es un detalle de una sola sesión, o el problema ya no existe.

Debajo de la tabla, para cada **aplicar**, una línea con lo que pasa si se elige: qué se
escribe, dónde y quién lo hace (vos en esta sesión, o el usuario en otra). Si arreglarlo no
entra en esta sesión, decilo así.

**Ítem atascado**: si su registro ya muestra dos o más cierres que eligieron aplicarlo sin que
avanzara, decilo en la tabla ("elegido N veces, sin avance") y no ofrezcas otro "aplicar en
otra sesión". Las opciones pasan a ser: hacerlo ahora acá, lanzar ya una sesión en background
con su traspaso (`claude --bg`, si el entorno lo permite), o descartarlo.

Preguntá con `AskUserQuestion` (`multiSelect`, hasta cuatro opciones). Cada opción nombra el
ítem y la acción concreta, nunca el veredicto: "Arreglar las brechas de workstream ahora, en
esta sesión", no "Aplicar los 'aplicar'". Si hay más de cuatro, agrupá por veredicto y nombrá
los ítems en la descripción. Sumá siempre "Dejar abierto" y "Seguir con el cierre". Hacé lo
elegido, sacá del registro lo aplicado y lo descartado, y seguí con el paso 2.

### 2. Inventario
Recorré la sesión entera, no solo el final. Si la conversación fue resumida, el transcript
completo es `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects/*/$CLAUDE_CODE_SESSION_ID.jsonl`:
buscá ahí lo que el resumen pudo haber comido (decisiones, IDs, "después vemos"). Anotá cada
cabo de estas clases:

- **Tema abierto** del paso 0: cada uno es un cabo, aunque ya tenga hogar.
- **Decisión** que tomó el usuario o alguien más ("vamos con X", "no tocar Y").
- **Pendiente**: algo prometido o que falta ("falta que…", "después hago", un paso de un
  runbook sin correr), y de quién es.
- **Pregunta abierta** que le debe el usuario, otra persona o Claude.
- **Dato caro**: un ID, ruta, comando o *gotcha* que costó encontrar y no está escrito.
- **Trabajo en vuelo**: cambios sin commitear, branches sin pushear, PRs abiertos, worktrees,
  subagentes, comandos en background, crons de la sesión (`CronList`; mueren al cerrar).
- **Archivos sueltos**: lo creado fuera de un repo (`$TMPDIR`, `/tmp`, `~/Downloads`,
  `$CLAUDE_JOB_DIR/tmp`).
- **Mensajes sin mandar**: borradores para Slack, mails, comentarios en docs.
- **Tickets tocados** y **sesiones lanzadas** (`claude --bg`, handoffs).

Listo cuando cada cabo de la sesión tiene una línea, incluidos los de la primera mitad.

### 3. Probar el hogar de cada cabo
Para cada línea, encontrá dónde vive y **comprobalo con una herramienta**; nunca lo des por
guardado porque "se dijo". Ver **Dónde mirar** abajo. Marcá cada uno:

- ✅ **guardado** — el hogar existe y dice lo mismo que la sesión (con el link o ruta).
- ⚠️ **desactualizado** — el hogar existe pero quedó atrás (el ticket no tiene el último
  estado, la memoria dice algo que la sesión desmintió).
- ❌ **solo acá** — sin hogar, o en uno que se borra solo (`$TMPDIR` y `/tmp` se limpian;
  `$CLAUDE_JOB_DIR` se borra con el job; un cron de sesión muere al cerrar).

Un **tema abierto** solo es ✅ si su hogar dice que sigue abierto, **qué falta, de quién es y
cuál es el próximo paso**, y lo encuentra quien lo vaya a retomar: un ticket en el tracker
(preferido), el PR, o un handoff con su prompt para pegar. Una pregunta enterrada en un
comentario de una tarjeta ya cerrada no cuenta: se pierde.

Lo ya escrito en otro lado no se copia: se referencia. Listo cuando no queda ninguna línea
sin marca, y cada ✅ tiene su link o ruta.

**Qué hogar elegir.** La memoria es de una máquina y una cuenta: otra máquina, una sesión
desatendida o un compañero no la ven. Lo que tiene que valer en toda sesión de un proyecto (una
regla de proceso, un paso que siempre se corre, un dato del proyecto) va al repo (`CLAUDE.md`,
docs, un script o un check) o al tracker. La memoria queda para lo personal o lo propio de esta
máquina (preferencias, rutas locales, accesos) y para punteros cortos a donde vive el resto,
nunca para el estado de un proyecto que ya está en el tracker.

### 4. Veredicto
Uno de cuatro:

- **Cerrable** — no hay temas abiertos y todo está ✅.
- **Cerrable después de guardar** — no hay temas abiertos, pero hay ⚠️ o ❌ que se arreglan
  escribiendo algo (paso 6).
- **Se cierra con temas abiertos** — el usuario eligió cerrar igual en el paso 0. Se cierra
  recién cuando cada tema abierto está ✅ con qué falta, de quién y el próximo paso.
- **No cerrable todavía** — hay trabajo en vuelo que se corta al cerrar: un subagente o
  comando corriendo, cambios sin commitear que nadie más tiene, un ticket que esta sesión
  reclamó y dejó sin comentario de traspaso, un cron que hace falta. Esto vale aunque el
  usuario haya elegido cerrar igual: nombrá qué hay que esperar, parar o traspasar.

### 5. Mejoras
Mirá la sesión como una retro: los momentos de fricción, no el resultado. Cada candidata
tiene que señalar un **momento** concreto de la sesión; una sesión sin fricción no tiene
mejoras, y decirlo es una respuesta válida. La mayoría de los cierres terminan con cero o una
sugerencia.

**La vara: sirve en muchas sesiones.** Una candidata es sugerencia solo si cumple una de estas:

- **Se repite.** La misma fricción pasó en otra sesión. Probalo: un ítem abierto del paso 1 sobre
  lo mismo, o un `grep -l '<frase clave>'` en otros transcripts de `projects/`. Nombrá esa sesión.
- **Cambia toda sesión futura de un tipo.** Por ejemplo: toda revisión de PR, todo handoff,
  todo borrador de mensaje. Nombrá ese tipo de sesión.

Un detalle de una sola sesión (un ID, una ruta, la rareza de una herramienta, el *gotcha* de un
ticket) **no** es sugerencia. Si el trabajo sigue, va al ticket o a los docs del proyecto; si no,
se descarta. No se registra como mejora abierta.

**Preferí el arreglo que actúa al que recuerda.** El orden es: un script, check o hook (corre
solo), después un cambio a un skill (carga cuando corre el flujo), después una línea en el
`CLAUDE.md` del repo, y recién después memoria. La memoria se carga en toda sesión y solo
recuerda: proponela solo cuando nada de lo anterior sirve.

**Tres sugerencias como máximo.** Si pasan más, quedate con las tres que ayudan a más sesiones.

**Presupuesto de memoria.** Contá las líneas del índice `MEMORY.md`. Si pasa de 100, sumá una
sugerencia de fusionar: nombrá de dos a cinco archivos que dicen lo mismo y el archivo que pasan
a ser. Una memoria nueva actualiza o reemplaza la que ya cubre el tema.

Para encontrar candidatas, fijate en:

- El usuario **corrigió** a Claude o confirmó un enfoque poco obvio → si es una regla del
  proyecto, al `CLAUDE.md`/docs del repo; si es una preferencia personal, memoria `feedback`.
- Claude **buscó mucho** un archivo, ID o dato → un puntero en el `CLAUDE.md`/docs del repo;
  memoria `reference` solo si es propio de esta máquina.
- Un **error que un check atrapa** (lint, test, hook) → ticket para el check.
- Un **flujo a mano repetido** → skill nuevo, o ajuste a uno existente que falló.
- **Falta de acceso** o permisos que frenaron (modo auto bloqueando, una credencial) →
  `fewer-permission-prompts`, o pedírselo al usuario.
- **Memoria vieja o mal ubicada**: una memoria que la sesión desmintió → actualizarla o borrarla;
  una que es estado de proyecto o una regla que tiene que valer siempre → mudarla al repo o al
  tracker y dejar, como mucho, un puntero.
- Algo que **tiene que pasar después** y no es de esta sesión → ticket nuevo.

Listo cuando cada sugerencia nombra su momento, las sesiones a las que ayuda (`Ayuda: …`), su
destino y el texto concreto a escribir.

### 6. Ofrecer y aplicar
Mostrá una tabla corta: primero los cabos ⚠️/❌ con el arreglo propuesto, y las mejoras al
final. Una línea por fila: qué, dónde va, por qué. Después preguntá con `AskUserQuestion`
(`multiSelect`) qué aplicar, agrupando si son más de cuatro. Si el usuario eligió cerrar igual,
los arreglos de los temas abiertos van marcados como recomendados: sin ellos el tema se pierde.

Aplicá lo elegido. Las mejoras que el usuario no eligió pero quiere para después van al registro
del paso 1 (la herramienta de ideas o `abiertas.md`), con su `Ayuda: …`, para que el próximo
cierre las muestre primero. Lo que rechazó no se guarda. Las escrituras que salen de la máquina (tickets, comentarios, mensajes)
van solo si el usuario las eligió, y commit, push o merge solo con su OK explícito (las reglas
del repo mandan). Un handoff va a una ruta durable (el repo o `~/Downloads`), nunca a
`$TMPDIR`, con el formato del skill `handoff`.

Listo cuando cada elegida está escrita y verificada, y la respuesta termina con `## Cierre`:
el veredicto final, la tabla **Quedan abiertos** (tema, qué falta, quién, dónde quedó) si
hay temas abiertos, y la lista de dónde quedó cada cosa. Nunca digas "cerrable" a secas si
quedan temas abiertos: decí "se cierra con N temas abiertos".

## Dónde mirar

Cada repo dice en su `CLAUDE.md` / `AGENTS.md` dónde viven sus tickets y sus decisiones (un
tracker, un script, una carpeta de ADRs). Leelo antes de buscar, y usá lo que nombra.

| Hogar | Cómo comprobarlo |
| --- | --- |
| Ticket | Con la herramienta del tracker que nombra el repo (su script, `gh issue view`, el MCP): el estado coincide con el real y el último comentario dice dónde quedó. Uno nuevo se escribe en el idioma y formato que pide el repo. |
| PR / branch | `gh pr view <n> --json state,url,headRefName`; `git status` y `git log @{u}..` en cada repo y worktree tocado (`git worktree list`). |
| Decisión | El registro de decisiones del repo (ADRs, `docs/decisions/`) o el archivo de decisiones del proyecto. |
| Doc / plan | El archivo o el doc linkeado, leído, no recordado. |
| Memoria | El directorio de memoria que nombra el system prompt (índice `MEMORY.md`). Seguí las reglas de memoria del sistema: una idea por archivo, actualizar antes que duplicar. |
| Otra sesión | `claude agents --json` (o `ListAgents`): la sesión existe, sigue viva, y su prompt o handoff cubre el cabo. |
| Handoff | El archivo existe en una ruta durable y menciona el cabo. |
