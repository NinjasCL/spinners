# Spinners Verbs

Colección de verbos de spinner para [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview): las frases que rotan en la terminal mientras Claude (u otro LLM) trabaja en una operación — leyendo archivos, editando código, esperando la respuesta del modelo.

En lugar del eterno *Thinking…*, entérate de que la C.A.C.O. acaba de robar la máscara de Tutankamon, de que un cóndor vuela entre Arica y Magallanes, de que Bowser aplasta el centro de tu ciudad mientras el Dr. Wright te da consejos, de que Matt acaba de ganar la final sobre la arcilla de Santiago, de que King Watinga recibió el golpe número 20 — o de que, según Sun Tzu, la excelencia suprema es vencer sin combatir. Todo en español, y todo mezclable.

## Colecciones

| Archivo | Verbos | Origen |
| --- | --- | --- |
| [`carmen.json`](carmen.json) | 331 | Ingeniería inversa de *Where in the World Is Carmen Sandiego?* (1990), versión española |
| [`aves.json`](aves.json) | 432 | [Dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de NinjasCL |
| [`simcity.json`](simcity.json) | 143 | Ingeniería inversa de *SimCity* (SNES, 1991), parche de traducción al español |
| [`supertennis.json`](supertennis.json) | 156 | Simulación de *Super Tennis* (SNES, 1991) basada en su FAQ |
| [`mariopaint.json`](mariopaint.json) | 232 | Simulación de *Mario Paint* (SNES, 1992) basada en su FAQ |
| [`philosophy.json`](philosophy.json) | 264 | De Buda a los Andes: budismo, yoga, Musashi, Sun Tzu, filosofía andina, Tolle, Cábala, toltecas… |

**Total: 1.558 verbos** en español, listos para copiar y pegar.

### `carmen.json`

Extraído mediante ingeniería inversa del clásico *Where in the World Is Carmen Sandiego?* (Brøderbund, 1990) en su versión española. Mientras Claude piensa, tú persigues a Carmen y su banda C.A.C.O. por el mundo, con cada verbo etiquetado `[Carmen]`:

- La rutina del caso: investigar lugares, consultar el Atlas Larousse, introducir sexo, pelo, hobby y señas en la Computadora Interpol y pedir la orden de arresto, todo contra el reloj (cada acción cuesta horas)
- La Computadora Interpol: identificación, ascensos de Novato a Primer Detective y avisos siniestros — quizá la C.A.C.O. contrató un asesino para eliminarte
- 90 alertas de robo en 30 ciudades: la máscara de Tutankamon, el Buda de Oro, las joyas de la corona, el abominable Hombre de las Nieves…
- Vuelos desde Santiago a las 30 ciudades del mundo, con sus horas de viaje
- Testigos en decenas de lugares — del banco al criadero de perros — soltando la pista que delata al sospechoso
- Expedientes de Carmen y sus secuaces: Merey LaRoc, Dazzle Annie Nonker, Nick Brunch, Katherine Drib…
- Hardware MS-DOS de época: disquetes de 5,25", EGA/CGA/Hercules, PC Speaker, `CONFIG.SYS` y `KEYB SP` en `AUTOEXEC.BAT` para la ñ y las tildes

### `aves.json`

Generado a partir del [dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de [NinjasCL](https://github.com/NinjasCL): dos frases por cada una de las 216 aves chilenas, con cada verbo etiquetado `[Aves]` — el avistamiento con su distribución geográfica y nombre científico (*[Aves] Avistando un cóndor (Vultur gryphus) entre Arica y Magallanes*), más un dato curioso de *¿Sabías que?*.

### `simcity.json`

Extraído mediante ingeniería inversa del parche IPS de traducción al español de *SimCity* (SNES, 1991). Mientras Claude piensa, tú eres el alcalde, con cada verbo etiquetado `[SimCity]`:

- Del mapa 000 al 999 (y el 061, el favorito por su tierra firme), fundando la villa en enero de 1900
- Zonificación RCI, caminos, rieles, energía, policía y bomberos, y los 28 regalos: del molino llegado de Ámsterdam a la Estatua de Mario (seguro pensaste que era tuya)
- El Dr. Wright, asesor inspirado en Will Wright, saludando y aconsejando al nuevo alcalde
- Hitos de crecimiento: villa → ciudad → capital → metrópolis → megalópolis con 500,000 habitantes
- Desastres en vivo: soltar a Bowser desde el menú, apagar incendios mientras aplasta el centro y fusiones de núcleo
- Los impuestos al 7% que mantienen contentos a los vecinos, préstamos y el presupuesto de diciembre
- Trivia y datos curiosos (*¿Sabías que?*): Miyamoto y Will Wright, Soyo Oka, la versión de NES cancelada, el menú Debug difundido en 2009 y las perlas del parche al español, como la «taza de crimen»

### `supertennis.json`

Simulación de un partido de *Super Tennis* (SNES, 1991) basada en el FAQ clásico de Jdude84. Mientras Claude piensa, estás en la Court Central de Santiago viendo la gran final sobre arcilla chilena, pero en 16 bits, con cada verbo etiquetado `[Super Tennis]`:

- El Dream Match de Santiago punto a punto: la derecha más potente de John contra los passing shots del veterano Matt, hasta el «Match point, Matt»
- El juez de silla cantando «Quince - cero», «Deuce», «Ventaja, Matt» y «Juego, set y partido»
- Los golpes del manual: topspin con X, slice con A, globo con Y, voleas, efectos con L y R y saque rápido con B
- Cemento, pasto y arcilla: el bote alto del primero, el bote bajo del segundo y la bola que frena en la tierra
- Singles, Doubles y el World Circuit para ser número uno del mundo
- Trivia y datos curiosos (*¿Sabías que?*): los 20 tenistas y sus 20 habilidades, el truco de Nintendo Power para editarlos, Gene Siskel llamándolo su videojuego favorito y su vuelta por Switch Online

### `mariopaint.json`

Simulación de una sesión de *Mario Paint* (SNES, 1992) basada en el FAQ clásico de Brother Reed. Mientras Claude piensa, tienes el Super NES Mouse en la mano, con cada verbo etiquetado `[Mario Paint]`:

- La pantalla de título interactiva: el secreto de cada letra de MARIO PAINT, la O que explota como bomba y la canción oculta de Kazumi Totaka
- La mesa de dibujo: plumas, aerógrafo, 15 colores, 75 patrones, el pincel que rellena y el Undodog alérgico al silencio
- Los códigos del puerto 2: botón derecho y giros de 90° para los sellos, desbloqueados durante los créditos
- Animation Land y el compositor de 13 notas, donde ninguna canción famosa sobrevive sin sostenidos
- Gnat Attack: matamoscas en mano, guantes extra, los 15 íconos y King Watinga cayendo al golpe número 20
- Trivia y datos curiosos (*¿Sabías que?*): Mr. Crayon y sus 13 poses, la secuela cancelada *Mario Paint 64*, el Undodog regresando en Super Mario Maker y la guía oficial con las Tortugas Ninja

### `philosophy.json`

Mientras Claude piensa, tú meditas: 264 lecciones de sabiduría universal en formato «gerundio · lección», con cada verbo etiquetado `[Philosophy]`:

- Budismo: las cuatro nobles verdades y el Óctuple Sendero, de dukkha al nirvana
- El yoga de Patanjali: de los yamas al samadhi, pasando por pranayama y dharana
- Musashi: los cinco libros del camino de la estrategia y su Dokkōdō precepto a precepto
- Sun Tzu: *El arte de la guerra* — «Venciendo sin combatir · la excelencia suprema» — y los principios de liderazgo de Jocko Willink
- Filosofía andina: ama sua, ama llulla, ama quella, ayni y minka, los tres mundos y la chakana
- De la India: el Tirukkural tamil, el Bhagavad Gita, Hanuman, Ganesha y Kuan Yin
- Eckhart Tolle y el poder del ahora, los cinco principios del Reiki, las diez sefirot de la Cábala y los acuerdos toltecas de don Miguel Ruiz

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
- Cada set etiqueta sus verbos con su colección (`[Carmen]`, `[Aves]`, `[SimCity]`, `[Super Tennis]`, `[Mario Paint]`, `[Philosophy]`), para que al mezclar varios sets siempre sepas de dónde viene cada frase.

## Uso

### A mano

Copia el contenido del set que prefieras dentro de tu `settings.json` de Claude Code:

- Global: `~/.claude/settings.json`
- Por proyecto: `.claude/settings.json`

Si ya tienes otros ajustes y quieres mezclar sin perderlos, usa [jq](https://jqlang.github.io/jq/):

```bash
jq -s '.[0] * .[1]' ~/.claude/settings.json aves.json > ~/.claude/settings.json.new \
  && mv ~/.claude/settings.json.new ~/.claude/settings.json
```

### Con los scripts `spinners` y `mix`

El repo incluye tres piezas para armar tu `.claude/settings.json` sin copy-paste: `schema.json` (tus ajustes base), `spinners` (elige un set o mezcla varios) y `mix` (baraja todos). Necesitas [jq](https://jqlang.github.io/jq/).

Copia las piezas a tu proyecto con los nombres que espera el script:

```bash
mkdir -p .claude
cp schema.json spinners mix .claude/
cp aves.json         .claude/spinners-aves.json
cp carmen.json       .claude/spinners-carmen-sandiego.json
cp mariopaint.json   .claude/spinners-mariopaint.json
cp philosophy.json   .claude/spinners-philosophy.json
cp simcity.json      .claude/spinners-simcity.json
cp supertennis.json  .claude/spinners-supertennis.json
```

Y úsalo:

```bash
bash .claude/spinners                           # lista los sets disponibles
bash .claude/spinners carmen                     # un set, barajado
bash .claude/spinners philosophy --no-shuffle   # un set, en el orden del archivo
bash .claude/spinners --mix philosophy carmen    # varios sets, barajados
bash .claude/mix                                 # los seis sets, barajados
```

Detalles:

- Cada corrida reescribe `.claude/settings.json` con un orden aleatorio nuevo; los archivos de sets nunca se modifican.
- Los nombres aceptan cualquier prefijo único: `carmen` encuentra a `carmen-sandiego`.
- `mix` mezcla los seis sets (1.558 verbos); si copiaste solo algunos, edita su lista o usa `spinners --mix` con los tuyos.
- `schema.json` es la base que se fusiona con los sets (el del repo es un ejemplo): pon ahí tus ajustes, que las claves de un set los sobrescriben.

## Ejemplos

`carmen.json`:

> Tecleando C:\CARMEN>CARMEN.EXE en un 386 con MS-DOS 3.30
>
> [Carmen] ¡Alerta Interpol en El Cairo! ¡Han robado la máscara de Tutankamon! (+ 2 horas)
>
> [Carmen] Volando desde Santiago (Chile) a Katmandú (Nepal) (+22 horas)
>
> [Carmen] Testigo (playa): "Preguntó si los cocodrilos del Níger eran peligrosos para los nadadores" (+ 4 horas)
>
> [Carmen] ¡Enviando a la jefa de la banda, Carmen Sandiego, a una lóbrega mazmorra!
>
> [Carmen] Cargando KEYB SP en AUTOEXEC.BAT para teclear la ñ y las tildes

`aves.json`:

> [Aves] Avistando un cóndor (Vultur gryphus) entre Arica y Magallanes
>
> [Aves] ¿Sabías que el cóndor es una de las aves voladoras más grandes del mundo?
>
> [Aves] Avistando un pingüino de Magallanes (Spheniscus magellanicus) entre Atacama y Magallanes
>
> [Aves] ¿Sabías que el pingüino de Magallanes bucea hasta 100 m bajo el agua?

`simcity.json`:

> [SimCity] ¡BOWSER ATACA! El rey de los Koopas busca a Mario y Luigi
>
> [SimCity] Dr. Wright: «¡Felicidades por llegar a 30,000 personas! Ya eres un gran alcalde.»
>
> [SimCity] Convirtiendo la metrópolis en megalópolis con 500,000 habitantes
>
> [SimCity] Instalando la Estatua de Mario (seguro pensaste que era tuya)
>
> [SimCity] ¿Sabías que el parche al español escribió «taza de crimen»?

`supertennis.json`:

> [Super Tennis] Dream Match en Santiago: Escuchando «Match point, Matt»
>
> [Super Tennis] Escuchando al juez de silla cantar «Juego, set y partido, Matt»
>
> [Super Tennis] Cargando un topspin con X
>
> [Super Tennis] Alternando esquinas para hacer correr al rival
>
> [Super Tennis] Iniciando el World Circuit para ser número uno del mundo

`mariopaint.json`:

> [Mario Paint] Encendiendo la mecha de la O de MARIO
>
> [Mario Paint] Escuchando la canción de Totaka tras la explosión de la O
>
> [Mario Paint] Desbloqueando el botón derecho durante los créditos
>
> [Mario Paint] Dando el golpe número 20 a King Watinga
>
> [Mario Paint] ¿Sabías que King Watinga es una mosca robótica?

`philosophy.json`:

> [Philosophy] Venciendo sin combatir · la excelencia suprema de Sun Tzu
>
> [Philosophy] Veloz como el viento, quieto como el bosque · fuego al atacar, montaña al resistir
>
> [Philosophy] Ama sua · no robar
>
> [Philosophy] Floreciendo en el barro · como el loto, pureza desde lo turbio
>
> [Philosophy] Habitando el ahora · el presente es lo único que existe
>
> [Philosophy] Siendo impecable con las palabras · primer acuerdo

## Repos Similares

- https://github.com/AlexPl292/awesome-claude-spinners
- https://spinnerverbs.com/
- https://github.com/wynandw87/claude-code-spinner-verbs
- https://github.com/doublej/claude-verbs

## Créditos

- *Where in the World Is Carmen Sandiego?* — Brøderbund, 1990 (versión española), por origen de los textos de `carmen.json`.
- *SimCity* — Maxis/Nintendo, 1991 (parche de traducción al español), por origen de los textos de `simcity.json`.
- *Super Tennis* — Nintendo, 1991, por los personajes y mecánicas de `supertennis.json`; FAQ de Jdude84 (2000) como fuente.
- *Mario Paint* — Nintendo, 1992, por las herramientas, sellos, la música y King Watinga de `mariopaint.json`; FAQ de Brother Reed (2001) como fuente.
- *Philosophy* — del Buda y Patanjali a Musashi y Sun Tzu, del Tirukkural y el Bhagavad Gita a Eckhart Tolle, con la tradición andina, el Reiki, la Cábala y los acuerdos toltecas, por origen de las lecciones de `philosophy.json`.
- [chileanbirds-dataset](https://github.com/NinjasCL/chileanbirds-dataset) — NinjasCL, por los datos de las aves chilenas.

## Licencia

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/deed.es) — dedicación al dominio público: puedes copiar, modificar, distribuir y usar estos verbos para cualquier propósito, incluso comercial, sin pedir permiso. Ver el archivo [`LICENSE`](LICENSE).

Made with <i class="fa fa-heart">&#9829;</i> by <a href="http://ninjas.cl" target="_blank">Ninjas.cl</a>.
