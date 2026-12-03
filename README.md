# Gemini Notebook Meta-prompt | Text & Media v1.0

- **Version:** 1.0
- **Release Date:** 2026-11-26
- **Platform:** Gemini Notebook (with an LLM-agnostic, portable maintenance workflow)

A source-grounded meta-prompt system built around two isolated Gemini Notebooks—**`Meta-prompt | Text`** and **`Meta-prompt | Media`**—alongside a complete governance, auditing, and regression-testing framework.

Instead of executing the user's end task, each notebook transforms a creative, analytical, or research intent into **one self-contained, copy-ready prompt** grounded strictly in official vendor documentation and curated behavioral deltas.

---

## 1. Why This System Exists

Prompting rules diverge sharply across modern frontier LLMs, source-grounded workspaces, and multimedia generators—and vendor guides frequently mix conversational prompting advice with programmatic API payloads.

This system solves three recurring problems:

1. **Domain Isolation:** Separates text/reasoning models (`Meta-prompt | Text`) from image, video, omni, and TTS generators (`Meta-prompt | Media`) so provider-specific syntax, parameters, and vocal tags never bleed across tools.
2. **Evidence-Based Prompting:** Enforces a strict 3-level evidence hierarchy so prompts rely on verified vendor behavior rather than outdated habits, ritual chain-of-thought phrases, or invented flags.
3. **Zero API Leakage:** Strips SDK code, JSON payloads, CLI agent harnesses, and API-only parameters (`reasoning.effort`, `thinking_level`, `max_tokens`, etc.), keeping prompts strictly focused on conversational interfaces and separating UI controls cleanly outside the prompt block.

---

## 2. Repository Contents

The documentation package consists of **10 core Markdown files** organized into Governance, Text, and Media:

| File | Domain | Role |
| :--- | :--- | :--- |
| `Maintenance_SOP_v1.0.md` | Governance | Standard Operating Procedure (SOP) defining domain boundaries, conditional tool execution, evidence levels, source quality checks, invariants, and regression validation. |
| `Maintenance_Instruction_System_v1.0.md` | Governance | Reusable maintenance meta-prompt for operating updates with any modern LLM (with or without direct Gemini Notebook tools). |
| `Gemini_Notebook_Meta-prompt_Text_v1.0.md` | `Meta-prompt \| Text` | Canonical custom instruction system pasted into the settings of `Meta-prompt \| Text` (single source of truth). |
| `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md` | `Meta-prompt \| Text` | Editable notebook source listing covered text, reasoning, and web-research models, evidence levels, fallback rules, and exclusions. |
| `02_Deltas_Text_v1.0.md` | `Meta-prompt \| Text` | Curated behavioral deltas for all 11 active text/reasoning/research providers, covering what to add and what to avoid. |
| `Master_Dossier_Meta-prompt_Text_v1.0.md` | `Meta-prompt \| Text` | Master reference containing the model catalog, full audited inventory of 27 active sources, canonical scope note, reference to the canonical custom instruction file, delta template, regression test battery, and changelog. |
| `Gemini_Notebook_Meta-prompt_Media_v1.0.md` | `Meta-prompt \| Media` | Canonical custom instruction system pasted into the settings of `Meta-prompt \| Media` (single source of truth). |
| `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md` | `Meta-prompt \| Media` | Editable notebook source listing covered image, video, omni, and TTS generators, evidence levels, fallback rules, and exclusions. |
| `02_Deltas_Media_v1.0.md` | `Meta-prompt \| Media` | Curated behavioral deltas, UI control boundaries, and anti-patterns for all 10 active multimedia providers. |
| `Master_Dossier_Meta-prompt_Media_v1.0.md` | `Meta-prompt \| Media` | Master reference containing the modality catalog, full audited inventory of 19 active sources, canonical scope note, reference to the canonical custom instruction file, delta template, regression test battery, and changelog. |

> **Note on Additional Notebook Sources:** Both Master Dossiers (Section 2.1) list the exact official vendor URLs and local clean Markdown adaptations (e.g., `Gemini_Notebook_Operational_Guide.md`, `Perplexity_Prompt_Guide_Clean.md`, `*_Clean.md`, `Seedance_*_Prompt_Guide.md`) loaded inside each Gemini Notebook.

---

## 3. Covered Models and Evidence Levels

### 3.1. `Meta-prompt | Text` (11 Providers · 27 Verified Active Sources)

Backed by 23 official web links and 4 internal Markdown files.

| Provider | Covered Models / Families | Archetype | Evidence Level |
| :--- | :--- | :--- | :--- |
| **Anthropic** | Claude Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5, Fable 5.2 | Frontier native-reasoning (5.1) | Level 1 |
| **OpenAI** | GPT-6.2 Astra, GPT-6.2 Sol | Frontier native-reasoning (5.1) | Level 1 |
| **Google** | Gemini 4 Argon, Gemini 3, Custom Gems | Frontier native-reasoning (5.1) | Level 1 |
| **Google** | Gemini Notebook | Source-grounded workspace (5.2) | Level 1 |
| **Perplexity** | Search, Deep Research, Projects *(text, research, and documents only)* | Source-grounded workspace (5.2) | Level 1 |
| **Meta** | Muse Spark Open, Llama | Direct chat / open-weight (5.3) | Level 1 |
| **Alibaba** | Qwen | Direct chat / open-weight (5.3) | Level 1 |
| **xAI** | Grok 4.7 | Frontier native-reasoning (5.1) | Level 2 |
| **Z.ai** | GLM-5.3 *(text-only input)* | Direct chat / API-documented (5.3) | Level 2 |
| **Moonshot AI** | Kimi K3.1 Pro | Direct chat / API-documented (5.3) | Level 2 |
| **DeepSeek** | DeepSeek V4.1 Flash, V4 Pro | Direct chat / API-documented (5.3) | Level 2 |
| **Xiaomi** | MiMo-V2.6 Series (Pro, Flash, Pro-Ultraspeed) | Direct chat / API-documented (5.3) | Level 2 / 3 |

### 3.2. `Meta-prompt | Media` (10 Providers · 19 Verified Active Sources)

Backed by 12 official web links and 7 internal Markdown files.

| Modality | Archetype | Provider / Covered Generators | Evidence Level |
| :--- | :--- | :--- | :--- |
| **Conversational / Multi-reference Image** | 4.1 | **Google Nano Banana / Gemini Native Image:** Nano Banana 2.1, Pro, 2 Lite | Level 1 |
| **Multimodal Image \& Video (Omni)** | 4.1 / 4.3 | **Google Gemini Omni:** Gemini Omni 1.2 Flash | Level 1 |
| **Conversational Image** | 4.1 | **Kling AI:** Kling Image 4.0 | Level 1 |
| **Conversational Image** | 4.1 | **xAI Grok Image:** `grok-imagine-image-2.0` | Level 2 |
| **Parametric Image** | 4.2 | **Midjourney** | Level 1 |
| **Video / Reference-to-Video** | 4.3 | **Seedance:** Seedance 2.0, Seedance 2.5 | Level 1 |
| **Video / R2V with Lip-Sync** | 4.3 | **xAI Grok Video:** `grok-imagine-video-1.5`, `1.5-lite` | Level 2 |
| **Video with Synchronized Audio** | 4.3 | **MiniMax:** MiniMax H3 *(base and R2V modes; mandatory English)* | Level 1 |
| **Expressive Voice / TTS** | 4.4 | **Google Cloud Gemini TTS:** 3.8 Flash TTS, 3.8 Flash-Lite TTS | Level 1 |
| **Expressive Voice / TTS** | 4.4 | **ElevenLabs TTS:** Eleven v4, Eleven v3 | Level 1 |

---

## 4. Core Design Principles

### 4.1. 3-Level Evidence Hierarchy \& Graceful Fallback

- **Level 1:** Current official vendor prompting documentation or verified official delta loaded in the notebook. Applies the archetype plus model-specific rules and syntax.
- **Level 2:** Official capabilities/API documentation, family guide, prior-version guide, or labeled secondary guide only. Applies the archetype and documented capabilities, strips unverified syntax/API fields, and states the limitation outside the prompt.
- **Level 3:** Unlisted or undocumented model/version. Applies only the general core or modality archetype with zero invented parameters, flags, or cross-vendor syntax.

### 4.2. Format and Hygiene Invariants

Both notebooks enforce strict output invariants defined in `Maintenance_SOP_v1.0.md` (Section 6):

- **Copyable block integrity:** One single outer code block with zero nested triple-backtick fences (uses XML tags, `<<< ... >>>`, or bracketed placeholders to delimit user-pasted data).
- **Strict modality compliance:** Never asks text-only models (such as GLM-5.3) to accept visual attachments.
- **Zero chain-of-thought extraction:** Never asks models to reveal internal reasoning; requests conclusions, evidence, or verifications instead.
- **Language \& placeholder discipline:** Writes prompts in the user's requested language (unless officially required otherwise, e.g., English for MiniMax H3) and inserts editable placeholders (`[INSERT DIALOGUE]`, `[REFERENCE ROLE]`) instead of fabricating scripts.
- **UI control separation:** In `Meta-prompt | Media`, interface settings (duration, resolution, aspect ratio, reference slots, sustained voice style) are listed separately under **Recommended UI controls**.
- **Clean closing:** Output ends strictly at **Sources applied**, with no conversational filler, follow-up offers, or emojis.

### 4.3. Explicit Out of Scope

- API JSON payloads, SDK code, batch scripts, and API-only parameters (`reasoning.effort`, `thinking_level`, `max_tokens`, caching headers, server flags).
- Autonomous CLI agent configurations, coding harnesses (`AGENTS.md`, tool-calling JSON schemas), or programmatic pipelines.
- Direct execution of the user's underlying task (each notebook designs the prompt rather than performing the task).

---

## 5. How to Set Up and Use

### 5.1. Initial Setup in Gemini Notebook

1. **Create two separate notebooks** named `Meta-prompt | Text` and `Meta-prompt | Media`.
2. **Load the verified sources:**
    - Upload `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md` and `02_Deltas_Text_v1.0.md` into `Meta-prompt | Text`, along with the official URLs and clean `.md` guides listed in Section 2.1 of `Master_Dossier_Meta-prompt_Text_v1.0.md`.
    - Upload `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md` and `02_Deltas_Media_v1.0.md` into `Meta-prompt | Media`, along with the official URLs and clean `.md` guides listed in Section 2.1 of `Master_Dossier_Meta-prompt_Media_v1.0.md`.
3. **Configure custom instructions:**
    - Copy the full contents of `Gemini_Notebook_Meta-prompt_Text_v1.0.md` and paste them into the custom instructions of `Meta-prompt | Text`.
    - Copy the full contents of `Gemini_Notebook_Meta-prompt_Media_v1.0.md` and paste them into the custom instructions of `Meta-prompt | Media`.
4. **Verify in a clean chat:** Run at least one test prompt from **Section 6** of each Master Dossier in a brand-new notebook thread.

### 5.2. Everyday Usage

Open a **clean chat** in the relevant notebook and state:

- Your **target model or generator** (e.g., `Claude Opus 5.5`, `Perplexity Deep Research`, `Seedance 2.5`, `ElevenLabs v4`).
- Your **task, context, constraints, and desired deliverable**.

The notebook will return:

1. **Classification** (Target, archetype/modality, and Level 1, 2, or 3).
2. **Copy-ready prompt** (one clean, self-contained code block).
3. **Recommended UI controls** *(in `Meta-prompt | Media`, when applicable)*.
4. **Design decisions** (up to 3 brief bullets when non-obvious).
5. **Sources applied** (exact notebook sources used or fallback notice).

---

## 6. Maintenance and Scaling Workflow

This system is designed to be maintained by **any modern LLM**, whether it has direct Gemini Notebook tools or operates in portable copy-and-paste mode:

1. Start a maintenance session by attaching:
    - `Maintenance_SOP_v1.0.md`
    - The target `Master_Dossier_Meta-prompt_*_v1.0.md`
    - The target `02_Deltas_*_v1.0.md` (when adding, updating, or retiring models/sources)
    - The target `Gemini_Notebook_Meta-prompt_*_v1.0.md` (when auditing or modifying custom instructions)
2. Paste `Maintenance_Instruction_System_v1.0.md`, fill in the target notebook and task, and attach any new official URLs or guide excerpts.
3. **Follow the mandatory manual-paste pause (SOP Section 3.3):** Whenever custom instructions change, update sources first, manually paste the new instructions into Gemini Notebook, confirm saving, and only then run validation tests.
4. **Validate in clean chats (SOP Section 7):** Every update must pass clean-chat regression testing before updating the Master Dossier and closing the changelog.

### 6.1. Maintenance Cadence

- **Event-driven (priority):** On major model releases, when an official prompting guide is published for a Level 2 model, or after two recurring failures in clean chats.
- **Periodic review (monthly):** Audit source verification dates in both Master Dossiers, refresh clean adaptations as needed, and purge obsolete or empty-HTML sources.

---

## 7. Credits

Author: Eric Fabiani (@EricFabiani).

---

## 8. License

MIT License.

Copyright (c) 2026 Eric Fabiani.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.