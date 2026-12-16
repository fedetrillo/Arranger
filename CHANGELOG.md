# Changelog

## Unreleased

- **LUNA Builder SDK 3.1.3:** `vendor/luna.global.js` is now the 3.1.3 build (was 3.1.2). The manifest drops the unused `engines` field.

## 1.2.0 — 2026-12-02

- **Find your way in LUNA:** click a section, or pick it with ← →, and LUNA's timeline scrolls to it without moving the playhead. Double-click a section, or press Enter, to move the playhead to its start too.
- **One word for it:** the button is now **+ Version** (it was + Snapshot, + Foto…) in every language, matching the Versions row.
- **Delete a version you don't want:** right-click a version for Rename or Delete version. Deleting asks first, removes that version's playlists from every track and, if it was the one playing, goes to the version before it. The Original can't be deleted.
- **Fixed:** moving, removing, duplicating or copying a section could stop with "Marker was disposed" on LUNA versions that carry the markers along with the edit. Arranger now finds each marker again and only moves the ones that are not already in place.
- Built on the LUNA Builder SDK 3.1.2 Update 2. On a LUNA too old for it, the timeline just doesn't scroll; everything else works as before.

## 1.1.0 — 2026-11-30

- **Solid colours:** the accent colour is now one flat colour, without gradients.
- **Colour:** choose from the 7 accent colours, like in the other Add Ons (the button next to the theme switch).
- When LUNA closes the window or quits, the Add On now closes its connection to LUNA and stops, instead of staying behind.
- **Memory:** closing the window now unloads the Add On, so LUNA gets its memory back; it opens fresh next time.
- The guide's buttons no longer spill out of their box in some languages.

## 1.0.2 — 2026-11-26

- **Fixed on Windows:** LUNA on Windows sizes the page to the window's outer size, title bar and frame included, so the bottom 39 px and the right 16 px were hidden. The page now leaves that space out on Windows, so everything at the bottom and right edges shows in full.
- **Report copy:** Alt-click on the version now always says in the status bar that the report was copied. Where the system clipboard is blocked (seen on some Windows set-ups) it uses a fallback, and if that fails too it shows the report selected so you can copy it by hand.

## 1.0.1 — 2026-11-25

- A short getting-started guide: the first time it opens it asks for your language, then walks
  you through the window in it. The **Guide** button brings it back.

## 1.0.0 — 2026-11-23

- First release: song sections from markers; drag to move, Alt-drag to copy, duplicate, copy
  and paste, remove, on every track at once with audio, MIDI and automation.
- Snapshots: the song is kept as a protected Original on the first change; snapshots are
  playlist versions plus markers, saved in the session, switched with one click.
- Right-click menu, keyboard shortcuts, vivid colours per section.
- Dark and grey themes, 7 languages, Alt-click the version for a support report.
