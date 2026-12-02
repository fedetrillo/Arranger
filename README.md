# Arranger for LUNA

Try a new arrangement in seconds, without losing the original. Your markers become blocks you
drag around: move, copy, duplicate or remove a whole section on every track at once. Keep each
idea as a version and switch between versions with one click.

<p>
  <img src="docs/screenshot.png" alt="Arranger" width="900">
</p>

## Features

- **Sections from your markers.** Each section runs from its marker to the next; the last one
  runs to the end of the song. They show as coloured blocks sized by their length in bars.
- **Find your way in LUNA.** Click a section (or pick it with ← →) and LUNA's timeline scrolls
  to it; double-click it, or press Enter, to move the playhead to its start.
- **Drag to move, Alt-drag to copy.** A line shows where the section will land; everything after
  it moves to make room or close the gap.
- **Duplicate, copy, paste and remove** from the block's right-click menu, the icons in the list,
  or the keyboard: Cmd+D duplicates, Cmd+C / Cmd+V copy and paste after the chosen section,
  Delete removes, ← → pick a section.
- **Every track at once:** audio, MIDI and automation move with their section. Copies get their
  own marker (VERSE 2, VERSE 3…).
- **Versions.** The first time you change something, the song is kept as **Original** and you
  work on a copy. Every version is a playlist version on each track plus its markers, saved in
  the session. Click a version to switch the whole song to it; **+ Version** keeps the current
  state and goes on in a new copy; double-click to rename, right-click to rename or delete one you don't
  want (its playlists go from every track; the Original can't be deleted). The Original is never edited.
- **Undo arrangement** takes back what Arranger did since the last version switch.
- **Vivid colours**, one per section name, kept as you rearrange; markers that already have a
  colour keep theirs.
- **Dark and grey themes.**
- **7 languages:** English, Español, Català, Français, Deutsch, Italiano and Português.

## How to use it

1. Put a marker at the start of each section of the song.
2. Open **Arranger**: the sections appear as blocks.
3. Drag, Alt-drag, duplicate or remove sections and listen.
4. Click **Original** to hear the song as it was, and back to your version to compare. Use
   **+ Version** to keep an idea and try another.

Tempo and meter changes stay where they are; if your song has them inside a section, check them
after moving it.

The first time it opens, it asks for your language and then a short guide walks you through the
window in it; the **Guide** button brings it back whenever you need it.

## Support

If something does not work as expected, Alt-click the version number at the top of the window:
it copies a short report to paste in a message to fedetrillo@gmail.com.

## Install

Requires LUNA 3.1.2 or later. Install it from LUNA's Add On marketplace, or download
`arranger.lunaaddon` from the latest release and double-click it. Then open a session and choose
**Add Ons > Windows > Arranger**.

## En español

Prueba arreglos distintos de una canción sin perder el original. Las marcas son las secciones
(INTRO, VERSE, CHORUS…): arrastra una sección para moverla, Alt+arrastrar para copiarla,
duplícala o quítala, y toda la canción se recoloca en todas las pistas a la vez, con su audio,
MIDI y automatización. Arranger guarda la canción como estaba en una versión «Original» protegida
y te deja crear más versiones, cambiar entre ellas con un clic para comparar, renombrarlas y
borrar las que no te gusten. Clic en una sección y LUNA va hasta ella. Modo oscuro y gris,
7 idiomas.

## Licence

Copyright (c) 2026 Fede Trillo. All rights reserved. Free to install and use in LUNA; the code
may not be copied, modified or redistributed. See [LICENSE](LICENSE). The bundled LUNA Builder
SDK is Universal Audio's, under the Apache License 2.0: see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Contact: fedetrillo@gmail.com
