# 1. Scope and Included Models — Meta-prompt | Media

This notebook designs copy-ready prompts (and voice/TTS transcripts) for multimedia generators and editors across image, video, multimodal motion, and text-to-speech.

## Covered Models and Families

- Google Nano Banana / Gemini Native Image: Nano Banana 2.1, Nano Banana Pro, and Nano Banana 2 Lite (Level 1).
- Midjourney: parametric image generation (Level 1).
- Kling AI: Kling Image 4.0 (Level 1).
- xAI: Grok Image — grok-imagine-image-2.0 (Level 2).
- Seedance: Seedance 2.0 and Seedance 2.5 (Level 1).
- Google Gemini Omni: Gemini Omni 1.2 Flash (Level 1).
- MiniMax: MiniMax H3 — base and R2V modes with synchronized audio (Level 1).
- xAI Grok Video: grok-imagine-video-1.5 and 1.5-lite (Level 2).
- Google Cloud Gemini TTS: 3.8 Flash TTS and 3.8 Flash-Lite TTS (Level 1).
- ElevenLabs TTS: Eleven v4 and Eleven v3 (Level 1).

## Fallback Rule

Unlisted models or versions without loaded documentation automatically fall back to Level 3 (matching modality archetype without transferring syntax, tags, or parameters from other engines).

## Out of Scope

- Text, reasoning, coding, research, or document-analysis prompts (handled in `Meta-prompt | Text`).
- API JSON payloads, SDK code, batch scripts, or API-only fields.