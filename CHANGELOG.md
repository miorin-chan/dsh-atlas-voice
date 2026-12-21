# Changelog

## Unreleased

- Choose Draft glossary independently. Keep only Dictation refinement on by default.
  Refinement works with any speech engine.
  Development builds use local links to all three members.

## 0.1.2 — 2026-12-19

- Pin `@miorin/dsh-qwen3-asr` to `0.1.2` (shared verified model files in `DSH_HOME`, removal path guidance,
  and cancellable text refinement) and `@miorin/dsh-dictation-refine` to `0.1.1` (on-device Apple
  and explicit DSH model refinement, five independent rules, and consent gating).

## 0.1.1 — 2026-12-18

- Pin Qwen3-ASR to 0.1.1 for local CPU transcription on Windows, Linux and Intel Macs.
  Apple Silicon continues to use MLX by default.
- Keep Dictation refine at 0.1.0 and preserve both plugin rows and their default settings.
- Clarify the setup order. Enable the built-in Voice input first, then Qwen3-ASR, then prepare a model.

## 0.1.0 — 2026-12-18

- Group Qwen3-ASR voice input (off by default) and Dictation refine (on by default) in one plugin card.
- Clarify that automatic refinement currently works with Qwen only; manual refinement works from any source.
