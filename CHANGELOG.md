# Changelog

All notable changes to RLTactic are documented here.
Bu dosyada RLTactic'in tüm önemli değişiklikleri yer alır.

## [v1.0.3] - 2026-12-27

### Changed / Değişti
- **Pro IQ behaviour rules**: balanced/nuanced answers (trade-offs and
  situational exceptions instead of absolutes), user examples are treated
  as format/intent illustrations rather than literal content to copy, and
  nothing is presented as indispensable when alternatives exist. Applied
  to the online prompt, the help/fallback texts and softened board advice.

---

## [v1.0.3] - 2026-12-27

### Eklendi / D?zeltildi
- **?ngilizce ayar? kald?r?ld?:** Aray?z tamamen T?rk?e.
- **Yeni saha ara?lar?:** Savunma / H?cum dizilim presetleri ve **Aynala ?** butonu eklendi.
- **Animasyon h?z?:** Yava? / Normal / H?zl? se?ene?i.
- **Taktik notu:** Kaydedilen taktiklere k?sa not eklenebiliyor (k?t?phanede g?r?n?r).
- **Pro IQ daha ak?ll?:** Demo, aerial, flick/dribble, clear, pas konular? eklendi; selamla?ma/niyet alg?s? iyile?tirildi; T?rk?e yaz?m varyasyonlar? (speedfl?p vb.) tan?n?yor.
- **Kar??lama mesaj?** yenilendi, daha net ve k?sa.

---

## [v1.0.2] - 2026-12-27

### Fixed / Düzeltildi
- **Conversation handling**: greetings ("selam", "hi"), thanks, "who are
  you", help and goodbye are now answered locally and briefly instead of
  being sent to the flaky online API (which used to ramble back in long
  English). A greeting combined with a question ("selam, kickoff'ta ne
  yapmalıyım?") keeps the greeting and still answers the question.
- Online replies in the wrong language or excessively long are now
  rejected/truncated in favour of the smart local answer.
- New short welcome message plus quick-prompt chips (rotation, kickoff,
  speedflip, boost) under the chat input.

---

## [v1.0.1] - 2026-12-27

### Fixed / Düzeltildi
- **Pro IQ assistant rewritten**: the old version posted to an API that is
  now quota/rate limited (HTTP 402) and swallowed the error, replying with
  a useless generic message. The assistant now has a built-in local expert
  brain: it reads the live board (mode, player positions/labels), detects
  the topic (rotation, kickoff, boost, shadow defence, speedflip, half
  flip, wave dash, flip resets, air dribbles, 1v1, gamesense, fakes,
  powerslide) and answers concretely — including board-specific rotation
  analysis ("who is 1st/3rd man right now"). The online API is only tried
  for unmatched questions, with a timeout, and any failure falls back to a
  smart local answer instead of filler. Works fully offline.

---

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

[v1.0.3]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.3
[v1.0.3]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.3
[v1.0.2]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.2
[v1.0.1]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.1
[v1.0.0]: https://github.com/Bulakat/RLTactic/releases/tag/v1.0.0
