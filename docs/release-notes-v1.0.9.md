# Subtitle Atelier V1.0.9 — 字幕工坊

Release date: 2026-12-23

## Branding
- Rename the product identity to **Subtitle Atelier（字幕工坊）** in the command-line banner, Windows console title, generated ASS metadata, documentation, and version file.
- Add `Subtitle_Atelier.bat` as the primary Windows launcher.
- Retain `GGUF_Subtitle_Translator.bat` as a compatibility launcher forwarding all arguments to the new launcher.

## Compatibility preserved
- SRT / ASS input, translated-only and bilingual output.
- Per-subtitle direct translation, checkpoint/resume, and style regeneration.
- PLaMo PFML3 Direct, Index Direct, and Generic Chat Direct adapters.
- `--no-trans`, `--BS`, language/style switches, output naming, and checkpoint format.
- The original `config.json` is retained byte-for-byte in the release package, including the configured llama.cpp executable path, model settings, API key field, and ASS style settings.

## Validation
- Python compile check passed.
- Built-in `--self-test` passed.
- All 10 standalone test scripts passed, including the new brand identity and legacy launcher compatibility test.
- Real GGUF inference and Windows / Intel Arc playback rendering were not performed as part of this build.

## SHA256
```text
f4906a088432aba7fdeb93a48f93ddc01435052296a8bba868b00f325a244bcc  Subtitle_Atelier_V1.0.9.zip
```
