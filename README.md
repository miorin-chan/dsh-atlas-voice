# Voice Modular Improvement Plan

[简体中文](README.zh.md)

Choose three plugins independently on one card.
Only **Dictation refinement** starts enabled.

- **Voice input (Qwen3-ASR)** transcribes locally.
  Enable the built-in **Voice input** first, then enable Qwen3-ASR and prepare a model.
- **Dictation refinement** works with any speech engine.
  Choose a model for manual or automatic refinement.
  Decide separately whether to include custom terms.
- **Draft glossary** checks typed, pasted and dictated text locally.
  You decide which suggestions to apply.
  No microphone is needed.

If you use **Plugins → Modules** or **Settings → Atlas**, choose the independent plugins there.
Enabling this aggregate alongside them would duplicate plugin rows.
This three-member checkout uses local sibling builds and has not been released.

[Setup and maintenance](docs/README.md)
