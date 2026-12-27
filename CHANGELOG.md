# Changelog

All notable changes to RLTactic are documented here.
Bu dosyada RLTactic'in tüm önemli değişiklikleri yer alır.

## [v1.0.0] - 2026-12-27

First public release — and a big cleanup: several buttons shown in the UI
(PNG export, GIF, Save, Load Code, Clear, Reset, Clear All steps) had no
handlers attached and did nothing. They're all fixed now.

### Fixed / Düzeltildi
- **PNG export** now actually downloads the board as a PNG.
- **Save / Load tactics** library works: save named tactics to localStorage,
  load and delete them from cards with live thumbnails.
- **Tactic code share**: generate a compact code for the current board,
  paste it anywhere to load the same tactic.
- **Clear** (drawings), **Reset** (kickoff formation), **Clear All steps**
  buttons are functional again — all undoable.
- **Undo** now correctly removes drawn strokes (previously stroke undo did
  nothing), and **Redo** was added (button + Ctrl+Shift+Z / Ctrl+Y).
- **GIF button replaced with real video export (WebM)**: records the
  animation playback via `canvas.captureStream` + `MediaRecorder`.
  (The old GIF button had no implementation at all.)
- Animation steps now also store **drawings**, not just player positions,
  so playback shows strokes appearing per step.
- AI assistant: send button disables while waiting, real HTTP errors are
  handled instead of showing a misleading message.
- Service worker: proper versioned cache (`rltactic-v1.0.0`) with
  stale-while-revalidate — the PWA now genuinely works offline.
- Manifest icons corrected (real 192×192 icon generated), meta/OG tags and
  favicon added, zoom restriction removed for accessibility.

### Added / Eklendi
- **Circle tool** (was promised in the README but missing).
- **Eraser tool**: click any individual stroke to remove it.
- Keyboard shortcuts: `Ctrl+Z` undo, `Ctrl+Shift+Z` redo, `V/P/A/R/C/E`
  tools, `Space` play/stop.
- Version footer with release link; `v1.0.0` shown in the app.

---

[v1.0.0]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.0
