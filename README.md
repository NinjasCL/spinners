# Spinners Verbs

Colección de verbos de spinner para [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview): las frases que rotan en la terminal mientras Claude (u otro LLM) trabaja en una operación — leyendo archivos, editando código, esperando la respuesta del modelo.

En lugar del eterno *Thinking…*, entérate de que la C.A.C.O. acaba de robar la máscara de Tutankamon, de que se divisó un Cóndor entre Arica y Magallanes, de que Bowser está destruyendo tu ciudad mientras el Dr. Wright te da consejos, o de que Matt acaba de ganar la final sobre la arcilla de Santiago. Todo en español.

## Colecciones

| Archivo | Verbos | Origen |
| --- | --- | --- |
| [`carmen.json`](carmen.json) | 889 | Ingeniería inversa de *Where in the World Is Carmen Sandiego?* (1990), versión española |
| [`aves.json`](aves.json) | 432 | [Dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de NinjasCL |
| [`simcity.json`](simcity.json) | 125 | Ingeniería inversa de *SimCity* (SNES, 1991), parche de traducción al español |
| [`supertennis.json`](supertennis.json) | 158 | Simulación de *Super Tennis* (SNES, 1991) basada en su FAQ |

**Total: 1.604 verbos** en español, listos para copiar y pegar.

### `carmen.json`

Extraído mediante ingeniería inversa del clásico *Where in the World Is Carmen Sandiego?* (Brøderbund, 1990) en su versión española. Mientras Claude piensa, tú persigues a Carmen y su banda C.A.C.O. por el mundo:

- Mensajes de la Computadora Interpol (identificación, ascensos, graduaciones)
- Preguntas del Almanaque Interpol con sus respuestas
- Viajes desde Santiago y alertas de robos en cada ciudad del mundo
- Testimonios de testigos sobre las pistas del sospechoso
- Interrogatorios, órdenes de arresto y capturas de los secuaces
- Secretos y datos curiosos (*¿Sabías que?*): origen del nombre de Carmen, el Atlas Larousse antipiratería, la versión Enhanced de 1989 y trucos de investigación
- Hardware MS-DOS de época: ejecutando `carmen.exe` en IBM PC/AT 286, Intel 8086/8088, 512–640 KB de RAM, EGA/CGA/Hercules, disquetes de 5,25" y 3,5", PC Speaker y Tandy 1000

### `aves.json`

Generado a partir del [dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de [NinjasCL](https://github.com/NinjasCL): dos frases por cada una de las 216 aves chilenas — el avistamiento con su distribución geográfica y nombre científico, más un dato curioso de *¿Sabías que?*.

### `simcity.json`

Extraído mediante ingeniería inversa del parche IPS de traducción al español de *SimCity* (SNES, 1991). Mientras Claude piensa, tú eres el alcalde:

- Mensajes del Dr. Wright, el asesor del juego: felicitaciones por población y consejos de planificación
- Hitos de crecimiento: PUEBLO → CIUDAD → CAPITAL → METROPOLIS → MEGALOPOLIS
- Alertas y noticias: crimen, contaminación, embotellamientos, impuestos, el préstamo de SimCity Ahorros y Préstamos
- Desastres en vivo: Bowser buscando a Mario y Luigi, terremotos, tornados, accidentes aéreos, OVNIs en Las Vegas y desastres nucleares
- Acciones de alcalde y secretos de SNES: manzanas en dona sin tráfico, los 8 escenarios (de San Francisco a Freeland), truco de los $999,999 y Menú Debug
- Trivia y datos curiosos (*¿Sabías que?*): Miyamoto y Will Wright, Hideki Konno, Soyo Oka, el Mapa 061, el prototipo de NES y el Menú Debug descubierto en 2008

### `supertennis.json`

Simulación de un partido de *Super Tennis* (SNES, 1991) basada en el FAQ clásico de Jdude84. Mientras Claude piensa, tú estás en la Court Central de Santiago viendo la gran final del World Circuit sobre arcilla chilena, pero en 16 bits:

- La final de Santiago punto a punto: los passing shots del veterano Matt contra la derecha más potente de John, hasta el match point
- El juez de silla, el pelotero y la Court Central: marcador en vivo, marcas revisadas en la arcilla y pelotas siempre listas
- Todos los modos y canchas: Singles, Doubles y World Circuit viajando por Melbourne, París, Londres, Nueva York, Tokio, Nairobi, Beijing y Rio
- Los 20 personajes jugables y los 43 rivales de 1P vs CPU: del bullet service de Mark y la consistencia de Yuka a Bart, Jose, Minami, Hiroko y Yoko
- Jugadas de manual: topspin con X, soft hit con A, corner shots alternados, quick serve y spin con L y R
- Secretos y datos curiosos (*¿Sabías que?*): el código del jugador perfecto, las contraseñas del torneo, el jefe secreto Don J, la escena del edificio que se cae y curiosidades de desarrollo de 1991

## Formato

Todos los archivos usan el esquema `spinnerVerbs` de Claude Code (disponible desde la versión 2.1.23), sin claves extra:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["…", "…"]
  }
}
```

- `mode`: `"replace"` reemplaza los verbos por defecto; `"append"` agrega los tuyos a la lista existente.
- `verbs`: la lista de frases que rota mientras el agente trabaja.

## Uso

Copia el contenido de `carmen.json` o `aves.json` dentro de tu `settings.json` de Claude Code:

- Global: `~/.claude/settings.json`
- Por proyecto: `.claude/settings.json`

Si ya tienes otros ajustes y quieres mezclar sin perderlos, usa [jq](https://jqlang.github.io/jq/):

```bash
jq -s '.[0] * .[1]' ~/.claude/settings.json aves.json > ~/.claude/settings.json.new \
  && mv ~/.claude/settings.json.new ~/.claude/settings.json
```

## Ejemplos

`carmen.json`:

> ¡Alerta Interpol en El Cairo (Egipto)! ¡Han robado la máscara de Tutankamon! (+2 horas)
>
> Viajando desde Santiago a Tokio, Japón (+22 horas)
>
> Preguntando a un testigo: «El sospechoso se ha marchado en un barco que llevaba una bandera roja, blanca y negra» (+2 horas)
>
> ¡ORDEN DE ARRESTO GENERADA para Carmen Sandiego! Código Interpol [1, 0, 0, 4, 0, 1] emitido.
>
> ¿Sabías que? David Siefkin bautizó a Carmen Sandiego combinando a Carmen Miranda con un perro San Bernardo llamado Carmen
>
> Ejecutando C:\CARMEN>carmen.exe en un IBM PC/AT 286 a 12 MHz con 640 KB de RAM bajo MS-DOS 3.30

`aves.json`:

> ¡Se divisó Cóndor (Vultur gryphus) entre Arica y Magallanes!
>
> ¿Sabías que? El Cóndor es el ave voladora más grande y la que vuela más alto.
>
> ¡Se divisó Pingüino de Magallanes (Spheniscus magellanicus) entre Atacama y Magallanes!
>
> ¿Sabías que? El Pingüino de Magallanes bucea hasta 100 m bajo el agua.

`simcity.json`:

> Poniendo casas en las zonas residenciales y esperando a los primeros habitantes
>
> Dr. Wright: «¡Felicitaciones! Alcanzaste 500,000 habitantes: bienvenido a MEGALOPOLIS.»
>
> ¡BOWSER ATACA! El rey de los Koopas ha invadido la ciudad buscando a Mario y Luigi
>
> Recaudando impuestos municipales: una tasa del 7% mantiene contentos a los vecinos
>
> ¿Sabías que? Entre las 1,000 semillas (000-999), el Mapa 061 es famoso por tener más tierra firme para Megalópolis

`supertennis.json`:

> Escuchando al juez de silla anunciar «Match point, Matt» en Santiago
>
> Cargando un topspin con X para que la bola muerda la arcilla y suba sobre el hombro
>
> Dominando la red con Rich, genio de la volea perfecta y coraje sin igual
>
> Activando Perfect Player en Control 2 tras pulsar Select: R, R, Izq, Abajo, B, A, L, L
>
> ¿Sabías que? Si ganas los 4 Majors del World Circuit desbloqueas un duelo secreto contra el jefe Don J

## Repos Similares

- https://github.com/AlexPl292/awesome-claude-spinners
- https://spinnerverbs.com/
- https://github.com/wynandw87/claude-code-spinner-verbs
- https://github.com/doublej/claude-verbs

## Créditos

- *Where in the World Is Carmen Sandiego?* — Brøderbund, 1990 (versión española), por origen de los textos de `carmen.json`.
- *SimCity* — Maxis/Nintendo, 1991 (parche de traducción al español), por origen de los textos de `simcity.json`.
- *Super Tennis* — Nintendo, 1991, por los personajes y mecánicas de `supertennis.json`; FAQ de Jdude84 (2000) como fuente.
- [chileanbirds-dataset](https://github.com/NinjasCL/chileanbirds-dataset) — NinjasCL, por los datos de las aves chilenas.

## Licencia

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/deed.es) — dedicación al dominio público: puedes copiar, modificar, distribuir y usar estos verbos para cualquier propósito, incluso comercial, sin pedir permiso. Ver el archivo [`LICENSE`](LICENSE).

Made with <i class="fa fa-heart">&#9829;</i> by <a href="http://ninjas.cl" target="_blank">Ninjas.cl</a>.
