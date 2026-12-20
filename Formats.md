<!-- Generated from docs/formats/README.md: edit it there. -->
# File formats

The Toolbox's readers and writers follow these descriptions. Each page says what a file holds and how the games read it.
The apps that work on the files are in [the app guides](Home#the-apps).

## Interface and fonts

- [`phoenix-scene-format.md`](Formats-Phoenix-scene-format): Anno 117's and Anno 1800's Phoenix UI files, with
  `phoenix-schema.json` and `phoenix-schema-1800.json`.
- [`slug-font-format.md`](Formats-Slug-font-format): the glyph data of 117's fonts.
- [`anno2205-ui-format.md`](Formats-Anno2205-ui-format), [`anno2205-fire-movie-format.md`](Formats-Anno2205-fire-movie-format) and
  [`anno2205-fire-runtime.md`](Formats-Anno2205-fire-runtime): 2205's interface movies and how they run.

## Scripts and data the game declares

- [`lua-api.md`](Formats-Lua-api): Anno 117's Lua interface, with every class, field and method in `lua-api.json`.
- [`enums-117.md`](https://github.com/SunnyM00n/anno-toolbox/blob/v0.6.0/docs/formats/enums-117.md): every enum of Anno 117.
- [`csl.md`](Formats-Csl): Anno 2070's `.csl` scripts.

## Models, archives and saves

- [`rdm.md`](Formats-Rdm) and [`granny.md`](Formats-Granny): the model files.
- [`rda-format.md`](Formats-Rda-format), [`archive-map.md`](Formats-Archive-map) and [`filedb.md`](Formats-Filedb): archives and the
  file database.
- [`save-format.md`](Formats-Save-format) and [`save-emperor.md`](Formats-Save-emperor): saves.

## Islands and worlds

- [`map-and-world-files.md`](Formats-Map-and-world-files): where each game keeps its maps and worlds, and how they are loaded.
- [`anno2205-map-format.md`](Formats-Anno2205-map-format), [`anno1404-world-format.md`](Formats-Anno1404-world-format) and
  [`anno1701-world-format.md`](Formats-Anno1701-world-format).
- [`anno1701-property-ini.md`](Formats-Anno1701-property-ini) and [`anno1701-effects.md`](Formats-Anno1701-effects).

## Marks

Where a page marks a statement, the marks mean: **[F]** read from a file of the game; **[R]** the game's rule, not yet
seen in a run; **[I]** inferred or chosen by the Toolbox; **[open]** not known yet. An unmarked statement was read from
the files.

Next: [Rendering quality](Background-Rendering-quality). See also: [the documents' map](Home).
