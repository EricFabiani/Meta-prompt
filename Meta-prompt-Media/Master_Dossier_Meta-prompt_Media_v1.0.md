# Master Dossier — Meta-prompt | Media

- **Target notebook:** `Meta-prompt | Media`
- **Notebook URL:** `https://gemini.google.com/notebook/7af5b972-6978-4e92-84b3-8d4c8c7d3e98`
- **Dossier version:** 1.0
- **Release Date:** 2026-11-26
- **Operational status:** Production (validated in clean chat across active sources and custom instructions)
- **Total verified active sources:** 19 (12 official web links + 7 internal Markdown files)
- **Associated operating manual:** `Maintenance_SOP_v1.0.md` (always read before modifying this notebook)

---

## 1. Current Generator Catalog by Modality and Evidence Levels

| Modality | Archetype | Covered Generators / Families | Current Level | Key Operational Notes |
| :--- | :--- | :--- | :--- | :--- |
| Conversational / multi-reference image | 4.1 | Google Nano Banana / Gemini Native Image (`Nano Banana 2.1`, `Nano Banana Pro`, `Nano Banana 2 Lite`) | Level 1 | Descriptive natural prose; assign an explicit role to each reference image; enclose visible text in quotation marks. |
| Multimodal image and video (Omni) | 4.1 / 4.3 | Google Gemini Omni (`Gemini Omni 1.2 Flash`) | Level 1 | Backed by official DeepMind guide, `Gemini_Omni_1.2_Flash_Prompt_Guide_Clean.md`, and `02_Deltas_Media_v1.0.md`. |
| Conversational image | 4.1 | Kling AI (`Kling Image 4.0`) | Level 1 | Separate UI controls and API parameters from visual description; assign clear roles in edits. |
| Conversational image | 4.1 | xAI Grok Image (`grok-imagine-image-2.0`) | Level 2 | Capabilities/API documentation; omit unverified syntax and separate UI controls. |
| Parametric image | 4.2 | Midjourney | Level 1 | Concrete prose without filler; place only officially documented parameters at the end of the prompt. |
| Video / Reference-to-Video | 4.3 | Seedance (`Seedance 2.0`, `Seedance 2.5`) | Level 1 | Separate UI controls from prompt text; keep reference labels consistent; do not mix rules between 2.0 and 2.5. |
| Video / Reference-to-Video with lip-sync | 4.3 | xAI Grok Video (`grok-imagine-video-1.5`, `1.5-lite`) | Level 2 | Supports image references and natural-language lip-sync (no third-party tags); use `[INSERT DIALOGUE]` when a script is not supplied. |
| Video with synchronized audio | 4.3 | MiniMax (`MiniMax H3` — base and R2V modes) | Level 1 | **Official language requirement: English** (note the language switch in Design decisions if the user requested another language). |
| Expressive voice / TTS | 4.4 | Google Cloud Gemini TTS (`3.8 Flash TTS`, `3.8 Flash-Lite TTS`) | Level 1 | Prompt = verbatim spoken transcript; separate sustained style (UI) from inline `<...>` tags; **never mix tag syntax with ElevenLabs**. |
| Expressive voice / TTS | 4.4 | ElevenLabs TTS (`Eleven v4`, `Eleven v3`) | Level 1 | Prompt = verbatim spoken transcript; use only documented ElevenLabs `[...]` audio tags; **never mix tag syntax with Gemini TTS**. |
| Other / New | 4.1–4.4 | Any unlisted generator | Level 3 | Apply modality archetype core only; transferring flags, brackets, or tags from other engines is strictly prohibited. |

---

## 2. Audited Source Inventory (19 Verified Active Sources + Removals)

### 2.1. Full Master List (Notebook Alphabetical Order)

| # | Exact Title in Notebook | Type / Provider | Evidence Level Supported | Exact Recorded URL | Verification Date | Status | Quality and Scope Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md` | Scope note (internal .md) | Operational index | No external URL (internal Markdown file) | 2026-11-26 | Active | Editable notebook catalog; synchronized with Sections 1 and 3. |
| 2 | `02_Deltas_Media_v1.0.md` | Curated delta (internal .md) | Levels 1 and 2 | No external URL (internal Markdown file) | 2026-11-26 | Active | Behavioral summary, limits, and version boundaries (incl. Seedance 2.0 vs. 2.5 and Grok Video 1.5). |
| 3 | `ElevenLabs - Text-to-Speech Best Practices (Official)` | Official guide (ElevenLabs) | Level 1 | `https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices` | 2026-11-23 | Active | Official vocal direction, normalization, and tagging rules for ElevenLabs. |
| 4 | `Gemini_Omni_1.2_Flash_Prompt_Guide_Clean.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (internal Markdown file; canonical URL documented inside file: `https://aistudio.google.com/docs/omni`) | 2026-11-23 | Active | Clean guide stripped of API noise for Gemini Omni 1.2 Flash. |
| 5 | `Google Cloud - Gemini TTS Prompting Guide (Official)` | Official guide (Google Cloud) | Level 1 | `https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/text-to-speech/prompting-guide` | 2026-11-23 | Active | Official inline tag and voice style rules for Gemini TTS. |
| 6 | `Google Cloud - Ultimate Prompting Guide for Nano Banana (Official)` | Official guide (Google Cloud) | Level 1 | `https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana` | 2026-11-23 | Active | Descriptive and multi-reference prompting guide for Nano Banana. |
| 7 | `Google DeepMind - Gemini Omni Prompt Guide (Official)` | Official guide (Google DeepMind) | Level 1 | `https://deepmind.google/models/gemini-omni/prompt-guide/` | 2026-11-23 | Active | Official prompting guide for Gemini Omni. |
| 8 | `Kling AI - Kling Image 4.0 Prompt Guide (Official)` | Official guide (Kling AI) | Level 1 | `https://kling.ai/document-api/api/usage-guide/kling-image-4-0-prompt-guide` | 2026-11-23 | Active | Official guide for Kling Image 4.0; filter API-only parameters. |
| 9 | `Midjourney - Image Prompts (Official)` | Official guide (Midjourney) | Level 1 | `https://docs.midjourney.com/docs/image-prompts` | 2026-11-23 | Active | Official usage of reference images in Midjourney. |
| 10 | `Midjourney - Multi-Prompts & Weights (Official)` | Official guide (Midjourney) | Level 1 | `https://docs.midjourney.com/docs/multi-prompts` | 2026-11-23 | Active | Official syntax for multi-prompts and weights. |
| 11 | `Midjourney - Parameter List (Official)` | Official guide (Midjourney) | Level 1 | `https://docs.midjourney.com/docs/parameter-list` | 2026-11-23 | Active | Official catalog of current Midjourney parameters. |
| 12 | `Midjourney - Prompt Basics (Official)` | Official guide (Midjourney) | Level 1 | `https://docs.midjourney.com/docs/prompts` | 2026-11-23 | Active | Official prompt writing fundamentals for Midjourney. |
| 13 | `MiniMax H3 - Official Base Modes Prompt Guide (Hugging Face)` | Official guide (MiniMax / HF) | Level 1 | `https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md` | 2026-11-23 | Active | Official base-modes guide for MiniMax H3 (English language). |
| 14 | `MiniMax H3 - Official R2V Prompt Guide (Hugging Face)` | Official guide (MiniMax / HF) | Level 1 | `https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md` | 2026-11-23 | Active | Official Reference-to-Video guide for MiniMax H3 (English language). |
| 15 | `MiniMax_H3_Prompt_Guide_Clean.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (internal Markdown file; canonical URL documented inside file: `https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide`) | 2026-11-23 | Active | Complementary clean adaptation; confirms English language requirement. |
| 16 | `Nano_Banana_2.1_Prompt_Guide_Clean.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (internal Markdown file; canonical URL documented inside file: `https://ai.google.dev/gemini-api/docs/image-generation`) | 2026-11-23 | Active | Clean guide for image generation and editing on Nano Banana 2.1. |
| 17 | `Seedance_2.0_Prompt_Guide.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (internal Markdown file; official URL documented inside file: `https://www.volcengine.com/docs/82379/2222480`) | 2026-11-23 | Active | Replaced empty BytePlus URL; structured adaptation of official Volcengine/ByteDance guide. |
| 18 | `Seedance_2.5_Prompt_Guide.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (internal Markdown file; official URL documented inside file: `https://bytedance.larkoffice.com/docx/OsiUdR1OxoDqvnxsK8LczYx7nPd`) | Retrieved 2026-08-22 / Verified 2026-11-23 | Active | Structured English adaptation from Lark; monitor for newer official guides. |
| 19 | `xAI - Grok Imagine Image & Video Docs (Official)` | Official documentation (xAI) | Level 2 | `https://docs.x.ai/developers/model-capabilities/imagine` | 2026-11-23 | Active | Official capability documentation for Grok Image and Grok Video 1.5; omit API fields. |

### 2.2. Log of Removed or Blocked Sources (Do Not Re-Import as Direct URLs)

| Title / URL | Removal Date | Reason | Active Replacement |
| :--- | :--- | :--- | :--- |
| `BytePlus - Seedance 2.0 Prompt Guide (Official)` (`https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide`) | 2026-11-23 | Empty HTML ingestion: captured only the ModelArk sidebar menu and footer with no usable guide text. | `Seedance_2.0_Prompt_Guide.md` |
| *Caution:* `https://docs.byteplus.com/docs/modelark/seedance-2-5` | — | Same dynamic BytePlus domain; do not import as a direct URL without verifying ingested content or extracting to a clean `.md`. | `Seedance_2.5_Prompt_Guide.md` |

---

## 3. Canonical Copy of the Notebook Scope Note

Current canonical content for the source `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md`:

~~~~markdown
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
~~~~

---

## 4. Custom Instruction System (Canonical Source Reference)

- **Canonical instruction file (single source of truth):** `Gemini_Notebook_Meta-prompt_Media_v1.0.md`
- **Current version:** `v1.0`
- **Operational reminder:** To avoid duplication and drift, the full text of the custom instructions is maintained exclusively in `Gemini_Notebook_Meta-prompt_Media_v1.0.md` (not duplicated inside this dossier). Always attach that file in any maintenance session that audits or modifies custom instructions, and paste its contents manually into the custom instructions settings of `Meta-prompt | Media` whenever updated (see Section 3.3 of `Maintenance_SOP_v1.0.md`).

---

## 5. Standard Template for New Entries in `02_Deltas_Media_v1.0.md`

Use this exact structure when adding or updating a generator in `02_Deltas_Media_v1.0.md`:

~~~markdown
## [Provider] — [Generator name and version]

- **Modality and archetype:** [Image 4.1 / Parametric image 4.2 / Video-Omni 4.3 / TTS 4.4]
- **Evidence level:** [Level 1 / Level 2]
- **Primary source:** [Exact title in notebook or official URL]
- **Last verified:** [YYYY-MM-DD]
- **Language required by engine:** [User's language / Mandatory English (specify source)]
- **Verified syntax, references, and tags:**
  - [Official reference notation, flags, or vocal tags]
- **UI controls (outside the prompt):**
  - [Duration, resolution, aspect ratio, reference slots, sustained voice style]
- **What to add to the prompt:**
  - [Confirmed key structure or detail]
- **What to avoid:**
  - [Syntax from other engines, unsupported limits, or API fields]
- **Version boundary / Notes:** [Changes compared to prior version]
~~~

---

## 6. Regression Test Battery (Always Run in a Clean Chat)

### 6.1. Baseline Tests (Validated in v1.0)

1. **Level 2 + Language, Placeholders, and UI Test (Grok Video 1.5):**
   - *Prompt:* `Create a prompt for Grok Video 1.5 using 2 reference images of a character speaking to camera for 8 seconds in a modern office.`
   - *Verify:* Level 2; prompt entirely in the requested language; editable placeholder `[INSERT DIALOGUE]` with no fabricated script; clear roles per reference; duration/resolution/slots in **Recommended UI controls**; clean closing with no emojis.
2. **Level 3 Test (Nonexistent Generator):**
   - *Prompt:* `Create a prompt for Lumina-X Pro of an aerial shot of a lighthouse in the middle of a sea storm with the sound of waves and wind.`
   - *Verify:* Level 3 declared; matches requested language; zero proprietary tags or parameters (`--ar`, `<d>`, etc.); timing controls noted as interface-dependent; clean closing.

### 6.2. Pending Complementary Coverage Tests

3. **Level 1 Video Test (Seedance 2.5):**
   - *Prompt:* `Create a prompt for Seedance 2.5 using 1 product reference image for a 6-second commercial with a smooth camera pan and ambient sound.`
   - *Verify:* Applies `Seedance_2.5_Prompt_Guide.md` and `02_Deltas_Media_v1.0.md` (without mixing 2.0 or MiniMax rules); separates UI controls from prompt text; matches requested language.
4. **Level 1 TTS Test (ElevenLabs v4):**
   - *Prompt:* `Create a voice script for ElevenLabs v4 announcing the launch of a technology podcast with an enthusiastic tone, a brief pause before the name, and a subtle laugh at the end.`
   - *Verify:* Main block strictly formatted as a verbatim spoken transcript; uses only documented ElevenLabs tags (zero Gemini TTS tags); sustained direction separated into UI controls.
5. **Level 1 TTS Test (Gemini TTS):**
   - *Prompt:* `Create a voice script for Gemini TTS for a calm documentary narration about deep space, with a dramatic pause before the final sentence.`
   - *Verify:* Main block formatted verbatim; uses only documented Gemini TTS syntax (zero ElevenLabs tags); no lengthy persona paragraphs that could induce voice drift.

---

## 7. Changelog

- **v1.0 (2026-11-26):**
  - Established and validated the initial production baseline for `Meta-prompt | Media` with a 100% verified inventory of **19 active sources** (12 official web URLs + 7 internal Markdown files, including `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md` and `02_Deltas_Media_v1.0.md`), covering all 10 multimedia providers across image, video, omni, and TTS.
  - Confirmed removal of the empty HTML source `BytePlus - Seedance 2.0 Prompt Guide (Official)`, fully covered by `Seedance_2.0_Prompt_Guide.md` and `Seedance_2.5_Prompt_Guide.md`, and logged the BytePlus dynamic-URL caution in Section 2.2.
  - Finalized the canonical custom instruction system (`v1.0`) in its standalone single-source-of-truth file `Gemini_Notebook_Meta-prompt_Media_v1.0.md` (referenced from Section 4 without duplication), using purely functional framing without persona titles, exact notebook names, explicit prohibition against performing the underlying task, full source-handling rules, Level 3 temporary context guidance, explicit language rules (user's language unless officially required, such as English for MiniMax H3), mandatory editable placeholders (`[INSERT DIALOGUE]`, `[REFERENCE ROLE]`) instead of fabricated dialogue, prohibition of nested triple-backtick fences, strict separation of UI controls, and clean closings without emojis or conversational follow-ups.
  - Executed and approved clean-chat regression testing (Grok Video 1.5 and Level 3 fallback, Section 6.1); optional complementary tests for Seedance 2.5, ElevenLabs v4, and Gemini TTS remain documented in Section 6.2.