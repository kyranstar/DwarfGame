# DwarfGame

**A Dwarf Fortress-like world simulation rendered in a CP437 ASCII terminal — procedurally generated terrain, drifting weather, and named dwarves, all drawn with code page 437 glyphs.**

<p align="center">
  <img src="docs/screenshot.png" width="560" alt="A generated world drawn in CP437 glyphs: green grass, brown dirt, pale sand and blue water, with grey clouds drifting overhead and dwarves marked by their initials across the top row.">
</p>

DwarfGame builds a tile world from layered Simplex noise — terrain height, temperature and precipitation — classifies it into biomes, spawns a handful of procedurally-named dwarves, and animates clouds and water over a fixed-timestep tick loop. Everything is shown through a code page 437 terminal emulator with per-tile foreground/background colours and a scrollable viewport.

## Features

- **Procedural world generation** — Simplex-noise terrain (rock / grass / dirt / sand / water by elevation) plus independent temperature and precipitation maps, classified into biomes (tundra, boreal forest, savanna, tropical rainforest, and more).
- **Dwarves** — built by a factory with a syllable-based name generator (prefix/middle/suffix syllables with vowel–consonant rules, read from a name corpus), plus gender, age, birthday and a skill map; drawn on the map by their first initial.
- **Fixed-timestep simulation** — a game loop that decouples updates (10/sec) from frames (30/sec), advancing an in-world calendar five minutes per tick.
- **Weather & water** — clouds drift, gather moisture from the precipitation map and rain out; a water-level model evaporates surplus water and runs it off to neighbouring tiles.
- **CP437 ASCII rendering** — a code page 437 terminal (glyphs from `res/cp437.png`) with a layered draw order (tiles → entities → clouds), each cell recoloured via a lookup table, a side console log, and mouse tile highlighting.
- **A\* pathfinding** — an A\* pathfinder with Bresenham line plotting over the tile graph (with unit tests).

## Run it

Eclipse Java project (Java 8). Put **Guava 17** and **JUnit 4** on the classpath and launch `main.Main`: it opens a Swing window sized to a 78×44 CP437 grid, generates a world four times that size in each dimension, and spawns five dwarves. Pan the viewport with **W / A / S / D**; left-click to highlight a tile.

Heads up: two referenced classes are not present in the repository — `main.Game` imports `game.entity.dwarf.DwarfManager`, and `game.map.weather.Biome` imports `game.math.units.TemperatureUnit` — so it will not compile until those are supplied.

## How it works

`GameMapCreator` fills a `GameMap` from three noise passes (terrain, temperature, precipitation). Each tick, `GameLoop` drains queued input, advances the map's `Calendar`, and steps the weather and water simulation. To draw, `GameMap.draw` writes `AsciiCharacterData` into a layered `Display` buffer, and `AsciiPanel` blits the matching CP437 glyphs — foreground and background recoloured through a `LookupOp` — into an offscreen image that backs the Swing panel.

Tech: Java 8 · Swing · CP437 AsciiPanel (Trystan Spangler) · Guava · JUnit
