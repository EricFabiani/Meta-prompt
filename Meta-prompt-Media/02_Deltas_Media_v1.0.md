# Master behavioral deltas: Multimedia generators (image, video, omni, and TTS).

- **Last verified:** 2026-11-26
- **Purpose:** Concise, verified rules, UI control boundaries, and anti-patterns for all 10 multimedia providers in this notebook. Prevents cross-provider tag/syntax mixing and API leakage.

---

## Midjourney (Image — Parametric).

- **Archetype:** 4.2 Parametric image generator (Level 1 — 4 official Midjourney docs loaded).
- **What to add:** Clear, concrete descriptive prose focused on visible elements; place only current, documented parameters and multi-prompt weights (`::`) at the end of the prompt.
- **What to avoid:** Unverified parameters from outdated versions, keyword stuffing, or conversational chat phrasing.

---

## Google Nano Banana / Gemini Native Image (2.1, 2 Lite, Pro).

- **Archetype:** 4.1 Conversational & multi-reference image generator (Level 1 — official clean guide + Cloud blog loaded).
- **Model selection:** Use **Nano Banana 2.1** as primary workhorse (1K/2K/4K, Web + Image Search grounding, video-to-image); **Nano Banana Pro** for complex reasoning, brand consistency, high-fidelity text, and interleaved text+image outputs; **Nano Banana 2 Lite** only for speed/cost (not optimized for multi-reference or multi-turn editing; no Search grounding). **Imagen** is shut down.
- **What to add:** Hyper-specific natural language, context/intent, semantic negative prompts ("empty, deserted street" instead of "no cars"), exact quoted text (best to generate text first, then image), explicit preservation rules in edits, and camera/lighting terminology. Supports up to 14 reference images (2.1/3.1 Flash: up to 10 objects + 4 characters; Pro: up to 6 objects + 5 characters + 3 style refs).
- **UI controls (outside prompt):** Aspect ratio (including `1:4`, `4:1`, `1:8`, `8:1` on 2.1/3.1 Flash), resolution (`1K`, `2K`, `4K` uppercase `K`; `512px` only on 3.1 Flash), and Search grounding toggle.
- **What to avoid:** Audio inputs (unsupported); real-world people from web search grounding; expecting exact output image counts.

---

## Kling Image 4.0 (Image — Conversational / Commercial / Multi-panel).

- **Archetype:** 4.1 Conversational & multi-reference image generator (Level 1 — official Kling Image 4.0 Prompt Guide loaded).
- **What to add:** Explicit layout relationships between subjects and verbatim quoted typography (brand name, headline, slogan, hierarchy, alignment). For reference-based series or storyboards, declare reference asset roles clearly (`@ref_1: ...` where supported by the surface) and organize sequential panels or slides cleanly (`=== SLIDE 1 ===` or `Panel 1: ...`).
- **UI controls (outside prompt):** Output type (`series` / count), resolution (up to native 4K / 10-bit HDR where supported), aspect ratio, and reference image slots.
- **What to avoid:** Inserting cURL/JSON API payloads into user-facing prompts.

---

## Grok Image (`grok-imagine-image-2.0`).

- **Archetype:** 4.1 Conversational & multi-reference image generator (Level 2 — official capability doc loaded; no full stylistic guide).
- **Verified capabilities:** Text-to-image generation and multi-image editing combining up to 5 reference images; 1K & 2K resolution; up to 10 images per request in API.
- **What to add:** Natural-language generation or editing instructions that explicitly state what changes, what stays preserved, and each reference image's role.
- **What to avoid:** Inventing Grok-specific flags or inserting API request syntax.

---

## Gemini Omni 1.2 Flash (Video & Multimodal Editing).

- **Archetype:** 4.1 / 4.3 Video & multimodal motion generator (Level 1 — official clean guide + DeepMind guide loaded).
- **Verified limits & UI controls (outside prompt):** 3–15s whole seconds (default 10s); `16:9` (default) or `9:16`; `360p`, `720p` (default), `1080p`, `4k`. Up to 6 reference images (max 3 per character, max 2 characters). Reference videos: new generation only (audio ignored; max 3s each; up to 3 clips for 3–10s output, 1 clip for 11–15s). First+last frame interpolation: 3–10s only. Extension: end-of-clip only, 3–10s per turn, max 30s total, 10s lookback window.
- **What to add:**
  - Explicitly request `"In a single unbroken scene"` / `"No scene cuts"` if a single continuous shot is needed (Omni defaults to multi-shot).
  - For edits, keep prompts simple and append `"Keep everything else the same"`.
  - Place exclusions directly in the main prompt (`No dialogue`, `No extra sound effects`)—there is no dedicated negative prompt field.
  - Specify desired audio/music explicitly and quote visible on-screen text.
  - Use natural language or `[0-5s]` timecodes for pacing (timestamps reset to `0s` on extensions).
- **What to avoid:** Deprecated control tags (`<FIRST_FRAME>`, `<LAST_FRAME>`, `<IMAGE_REF_0>`, `<VIDEO_REF_0>`); vague motion prompts ("make it move"); audio inputs/voice editing; YouTube URLs; adding new spoken dialogue when extending an uploaded video with speech.

---

## Seedance (2.0 and 2.5).

- **Archetype:** 4.3 Video & multimodal motion generator (Level 1 — official adaptations for 2.0 and 2.5 loaded).
- **What to add:** Always identify version (2.0 vs. 2.5) and task type (text-to-video, reference-based, editing, extension). Assign an explicit role to every image, video, or audio reference and keep subject labels consistent. Organize complex events into numbered shots (prefer one principal camera movement per shot; describe observable physical motion and emotion rather than abstract labels). Separate visual and sound instructions clearly.
- **What to avoid:** Putting generation parameters inside prompt prose; overloading too many competing references; assuming Seedance 2.0 reference notation or limits transfer automatically to 2.5; forcing rigid second-by-second timestamps on 2.0 when narrative order works better.

---

## MiniMax H3 (Video + Synchronized Audio).

- **Archetype:** 4.3 Video & multimodal motion generator (Level 1 — official Hugging Face base + R2V guides and clean summary loaded).
- **What to add:**
  - Write prompts in **English** using the documented structured fields (`integrated_multimodal_description`, `overall_soundscape`, `non_diegetic_music`, plus mode alignment line for I2VA/FL2VA/L2VA).
  - Describe overall scene first, then numbered shots `[Shot 1]`, `[Shot 2]` with single cut timestamps (`At 00:03.500, the camera cuts to...`—never ranges like `[5s-8s]`).
  - Place verbatim on-screen text in English double quotes in its original language; place spoken dialogue/lyrics in `<d>...</d>` tags with speaker IDs `(S1)`, `(S2)` outside the tags, keeping `, . ? !` and avoiding ellipses.
  - For R2V, use documented retention/audio markers (`fully_copy`, `partially_copy`, `reference`, `weak_reference`; `fully_preserved`, `partially_preserved`) and panel references (`<Picture N>`).
- **UI controls (outside prompt):** Native 1344x768 (16:9, multiples of 32); length in frames at 24fps (default 124, approx. 5s, snapped to `17k+5`).
- **What to avoid:** Negative prompt ban lists (BasicGuider at cfg 1 has no negative branch; ban lists inject unwanted concepts); leaving audio fields blank when unwanted speech occurs; unofficial ComfyUI community embeddings unless the user explicitly works in ComfyUI.

---

## Grok Video (`grok-imagine-video-1.5` and `1.5-lite`).

- **Archetype:** 4.3 Video & multimodal motion generator (Level 2 — official capability doc loaded; no full stylistic guide).
- **Verified capabilities:** Up to 15s, `480p`/`720p`/`1080p`, lip-synced speech. `grok-imagine-video-1.5` supports up to 14 reference images, 3 voice references, pinned first/last/mid-video frames, editing, and extension from last frame; `1.5-lite` covers text/image-to-video with lip-synced speech up to 1080p and 15s.
- **What to add:** Clear video archetype structure (subject, action, camera, visual style, lip-synced dialogue, explicit role for each image/voice reference and pinned frame).
- **What to avoid:** Inventing unverified tag syntax or transferring MiniMax/Seedance notation to Grok Video.

---

## Gemini TTS (3.8 Flash TTS and 3.8 Flash-Lite TTS).

- **Archetype:** 4.4 Expressive text-to-speech (Level 1 — official Google Cloud guide loaded).
- **What to add:** Treat the text body strictly as a **verbatim spoken transcript**. Put sustained turn-level direction in the interface's style setting (outside the transcript) and point-in-time vocal events inline using Gemini TTS syntax (e.g., `<short pause>`, `<gasp>`).
- **What to avoid:** Long "Audio Profile" / "Director's Notes" paragraphs or meta-instructions telling the model to keep voice identity steady (they cause voice drift); putting immutable traits (age, gender, permanent accent) in style instead of voice selection; mixing ElevenLabs `[bracket]` tags into Gemini TTS.

---

## ElevenLabs TTS (Eleven v4 and Eleven v3).

- **Archetype:** 4.4 Expressive text-to-speech (Level 1 — official ElevenLabs Best Practices loaded).
- **What to add:** Treat the main text as a verbatim spoken transcript with natural speech structure and normalized numbers/acronyms. Direct delivery and non-verbal cues using square-bracket audio tags (e.g., `[whispers]`, `[sighs]`, `[laughs]`, `[low, gravelly voice]`, `[short pause]`) placed strategically before or after the modified phrase; match tags to the selected voice's character.
- **What to avoid:** SSML `<break>` tags on Eleven v4 and v3 (unsupported—use audio tags, punctuation, or ellipses instead); non-auditory stage directions (`[standing]`, `[grinning]`, `[pacing]`); mixing Gemini TTS `<angle-bracket>` vocal tags into ElevenLabs.