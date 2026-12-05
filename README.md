# Spinners Verbs

Colección de verbos de spinner para [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview): las frases que rotan en la terminal mientras Claude (u otro LLM) trabaja en una operación — leyendo archivos, editando código, esperando la respuesta del modelo.

En lugar del eterno *Thinking…*, entérate de que la C.A.C.O. acaba de robar la máscara de Tutankamon, o de que se divisó un Cóndor entre Arica y Magallanes. Todo en español.

## Colecciones

| Archivo | Verbos | Origen |
| --- | --- | --- |
| [`carmen.json`](carmen.json) | 861 | Ingeniería inversa de *Where in the World Is Carmen Sandiego?* (1990), versión española |
| [`aves.json`](aves.json) | 432 | [Dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de NinjasCL |

**Total: 1.293 verbos** en español, listos para copiar y pegar.

### `carmen.json`

Extraído mediante ingeniería inversa del clásico *Where in the World Is Carmen Sandiego?* (Brøderbund, 1990) en su versión española. Mientras Claude piensa, tú persigues a Carmen y su banda C.A.C.O. por el mundo:

- Mensajes de la Computadora Interpol (identificación, ascensos, graduaciones)
- Preguntas del Almanaque Interpol con sus respuestas
- Viajes desde Santiago y alertas de robos en cada ciudad del mundo
- Testimonios de testigos sobre las pistas del sospechoso
- Interrogatorios, órdenes de arresto y capturas de los secuaces

### `aves.json`

Generado a partir del [dataset de aves de Chile](https://github.com/NinjasCL/chileanbirds-dataset) de [NinjasCL](https://github.com/NinjasCL): dos frases por cada una de las 216 aves chilenas — el avistamiento con su distribución geográfica y nombre científico, más un dato curioso de *¿Sabías que?*.

## Formato

Ambos archivos usan el esquema `spinnerVerbs` de Claude Code (disponible desde la versión 2.1.23), sin claves extra:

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

`aves.json`:

> ¡Se divisó Cóndor (Vultur gryphus) entre Arica y Magallanes!
>
> ¿Sabías que? El Cóndor es el ave voladora más grande y la que vuela más alto.
>
> ¡Se divisó Pingüino de Magallanes (Spheniscus magellanicus) entre Atacama y Magallanes!
>
> ¿Sabías que? El Pingüino de Magallanes bucea hasta 100 m bajo el agua.

## Repos Similares

- https://github.com/AlexPl292/awesome-claude-spinners
- https://spinnerverbs.com/
- https://github.com/wynandw87/claude-code-spinner-verbs
- https://github.com/doublej/claude-verbs

## Créditos

- *Where in the World Is Carmen Sandiego?* — Brøderbund, 1990 (versión española), por origen de los textos de `carmen.json`.
- [chileanbirds-dataset](https://github.com/NinjasCL/chileanbirds-dataset) — NinjasCL, por los datos de las aves chilenas.

Made with <i class="fa fa-heart">&#9829;</i> by <a href="http://ninjas.cl" target="_blank">Ninjas.cl</a>.
