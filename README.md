# Voice Modular Improvement Plan

[简体中文](README.zh.md)

Use Qwen3-ASR for local voice input and refine dictated drafts from one plugin card.
Dictation refine is on by default. Qwen3-ASR is off by default.
For transcription, enable the built-in **Voice input** first, then enable **Qwen3-ASR** on this card.
Open Qwen3-ASR to prepare a model and select it for voice input.

Automatic refinement currently works only with Qwen, because only Qwen calls the optional text hook
at transcription time.
You can refine drafts manually from any input source.

[Setup and maintenance](docs/README.md)
