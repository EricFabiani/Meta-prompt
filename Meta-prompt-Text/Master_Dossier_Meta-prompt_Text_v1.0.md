# Master Dossier — Meta-prompt | Text

- **Target notebook:** `Meta-prompt | Text`
- **Notebook URL:** `https://gemini.google.com/notebook/08f77446-1fef-46c1-9309-906067c14b0a`
- **Dossier version:** 1.0
- **Release Date:** 2026-11-26
- **Operational status:** Production (validated in clean chat across active sources and custom instructions)
- **Total verified active sources:** 27 (23 official web links + 4 internal Markdown files)
- **Associated operating manual:** `Maintenance_SOP_v1.0.md` (always read before modifying this notebook)

---

## 1. Current Model Catalog and Evidence Levels

| Provider | Covered Models / Families | Primary Archetype | Current Level | Key Operational Notes |
| :--- | :--- | :--- | :--- | :--- |
| Anthropic | Claude Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5, Fable 5.2 | Frontier native-reasoning (5.1) | Level 1 | Avoid procedural micro-management and ritual thinking phrases. |
| OpenAI | GPT-6.2 Astra, GPT-6.2 Sol | Frontier native-reasoning (5.1) | Level 1 | Separate conversational rules from API parameters (`reasoning.effort`, etc.). |
| Google | Gemini 4 Argon, Gemini 3, Custom Gems | Frontier native-reasoning (5.1) | Level 1 | For long contexts, place source material first and the task at the end with a transition phrase. |
| Google | Gemini Notebook | Source-grounded workspace (5.2) | Level 1 | Anchor strictly to loaded sources; separate verified facts, inferences, and gaps. |
| Perplexity | Search, Deep Research, Projects (text, research, and documents only) | Source-grounded workspace (5.2) | Level 1 | Lexical specificity, explicit list caps, grounding safeguards (missing evidence and near-misses), native/domain citations without raw URLs; exclude API and media generation. |
| Meta | Muse Spark Open, Llama | Direct chat / open-weight (5.3) | Level 1 | Apply the general core and structured formatting per official guide. |
| Alibaba | Qwen | Direct chat / open-weight (5.3) | Level 1 | Extract conversational principles only; omit server/API flags. |
| xAI | Grok 4.7 | Frontier native-reasoning (5.1) | Level 2 | Explicitly specify when current web or public X content is needed, time scope, verifiable links, and tone. |
| Z.ai | GLM-5.3 | Direct chat / API-documented (5.3) | Level 2 | **Text-only input**; never suggest pasting images or visual diagrams in placeholders. Referenced via `02_Deltas_Text_v1.0.md`. |
| Moonshot AI | Kimi K3.1 Pro | Direct chat / API-documented (5.3) | Level 2 | Backed by official introductory guide and `02_Deltas_Text_v1.0.md`. |
| DeepSeek | DeepSeek V4.1 Flash, V4 Pro | Direct chat / API-documented (5.3) | Level 2 | Base documentation focused on API/overview; strip programmatic syntax. |
| Xiaomi | MiMo-V2.6 Series (Pro, Flash, Pro-Ultraspeed) | Direct chat / API-documented (5.3) | Level 2/3 | Initial coverage via API quickstart; declare Level 2 for date/identity context and Level 3 outside the quickstart. |
| Other / New | Any unlisted model | General core (Section 4) | Level 3 | Explicit fallback with no invented syntax, limits, or capabilities. |

---

## 2. Audited Source Inventory (27 Verified Active Sources + Removals)

### 2.1. Full Master List (Notebook Alphabetical Order)

| # | Exact Title in Notebook | Type / Provider | Evidence Level Supported | Exact Recorded URL | Verification Date | Status | Quality and Scope Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md` | Scope note (internal .md) | Operational index | No external URL (internal Markdown file) | 2026-11-26 | Active | Synchronized with Section 3 (includes Perplexity Level 1, `Claude Opus 5`, and Perplexity multimedia exclusion). |
| 2 | `02_Deltas_Text_v1.0.md` | Curated delta (internal .md) | Levels 1 and 2 | No external URL (internal Markdown file; internally references `https://docs.z.ai/guides/llm/glm-5.3` and `https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart`) | 2026-11-26 | Active | Behavioral rules for all 11 active providers (includes Perplexity Level 1 and aligned archetypes 5.1/5.2/5.3). |
| 3 | `Alibaba Cloud - Qwen Prompt Engineering Guide (Official)` | Official guide (Alibaba Cloud) | Level 1 | `https://www.alibabacloud.com/help/en/model-studio/prompt-engineering-guide` | 2026-11-25 | Active | Filter API/server parameters; retain conversational rules. |
| 4 | `ChatGPT Learn - Prompting (Official)` | Official guide (OpenAI) | Level 1 | `https://learn.chatgpt.com/docs/prompting` | 2026-11-25 | Active | Official principles tailored to conversational interfaces. |
| 5 | `Claude Prompting Best Practices (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices` | 2026-11-25 | Active | Cross-cutting foundation for the Claude family. |
| 6 | `DeepSeek API Docs - Overview (Official)` | Official API documentation (DeepSeek) | Level 2 | `https://api-docs.deepseek.com/` | 2026-11-25 | Active | API/overview coverage; triggers Level 2 and requires stripping programmatic syntax. |
| 7 | `Gemini_Notebook_Operational_Guide.md` | Operational guide (internal .md) | Level 1 (Notebook) | No external URL (internal Markdown file) | 2026-11-25 | Active | Primary reference for Archetype 5.2 (source-grounded workspaces). |
| 8 | `Google - Gemini Prompt Design Strategies (Official)` | Official guide (Google) | Level 1 | `https://ai.google.dev/gemini-api/docs/prompting-strategies` | 2026-11-25 | Active | General prompting strategies for Gemini; filter API syntax. |
| 9 | `Google - Tips for Creating Custom Gems (Official)` | Official guide (Google) | Level 1 | `https://support.google.com/gemini/answer/15235603` | 2026-11-25 | Active | Specific guidance for Custom Gems instructions. |
| 10 | `Google AI Studio - Gemini 4 Argon Developer Guide (Official)` | Official guide (Google) | Level 1 | `https://aistudio.google.com/learn/gemini-4-argon-developer-guide` | 2026-11-25 | Active | Gemini 4 Argon guide; extract conversational principles and omit API parameters. |
| 11 | `Google Support - Gemini Notebook Help (Official)` | Official documentation (Google) | Level 1 | `https://support.google.com/gemininotebook/` | 2026-11-25 | Active | Official product capability reference for Gemini Notebook. |
| 12 | `Kimi Help Center - What Is a Prompt (Official)` | Official introductory guide (Moonshot AI) | Level 2 | `https://www.kimi.com/en/help/new-user-guide/what-is-prompt` | 2026-11-25 | Active | Introductory coverage; supplemented by `02_Deltas_Text_v1.0.md`. |
| 13 | `Meta AI - Llama Prompt Engineering Guide (Official)` | Official guide (Meta AI) | Level 1 | `https://dev.meta.ai/llama/docs/how-to-guides/prompting` | 2026-11-25 | Active | Official prompting rules for Llama models. |
| 14 | `Meta AI - Muse Spark Open Prompting (Official)` | Official guide (Meta AI) | Level 1 | `https://dev.meta.ai/docs/muse-spark-open/prompting` | 2026-11-25 | Active | Official prompting rules for Muse Spark Open. |
| 15 | `OpenAI - Rethinking Skills and Prompts for GPT-6 Astra (Official)` | Official guide (OpenAI) | Level 1 | `https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra` | 2026-11-25 | Active | Behavioral criteria for GPT-6 Astra; exclude agent/API configuration. |
| 16 | `OpenAI - Using GPT-6.2 Model Guidance (Official)` | Official guide (OpenAI) | Level 1 | `https://developers.openai.com/api/docs/guides/latest-model` | 2026-11-25 | Active | Current GPT-6.2 guide; separate chat principles from API parameters. |
| 17 | `Perplexity_Prompt_Guide_Clean.md` | Clean adaptation (internal .md) | Level 1 | No external URL in metadata (canonical URL documented inside file: `https://docs.perplexity.ai/docs/agent-api/prompt-guide`) | 2026-11-25 | Active | Clean adaptation stripped of Agent API code/parameters; covers specificity, list caps, grounding, and near-misses. |
| 18 | `Prompting Claude Fable 5.2 (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2` | 2026-11-25 | Active | Specific rules for Claude Fable 5.2. |
| 19 | `Prompting Claude Haiku 5.5 (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5` | 2026-11-25 | Active | Specific rules for Claude Haiku 5.5. |
| 20 | `Prompting Claude Opus 5 (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5` | 2026-11-25 | Active | Specific rules for Claude Opus 5. |
| 21 | `Prompting Claude Opus 5.5 (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5` | 2026-11-25 | Active | Specific rules for Claude Opus 5.5. |
| 22 | `Prompting Claude Sonnet 5.5 (Official)` | Official guide (Anthropic) | Level 1 | `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5` | 2026-11-25 | Active | Specific rules for Claude Sonnet 5.5. |
| 23 | `Tips for getting better answers from Perplexity - Perplexity Help Center` | Official guide (Perplexity Help Center) | Level 1 | `https://www.perplexity.ai/help-center/en/articles/13645819-tips-for-getting-better-answers-from-perplexity` | 2026-11-25 | Active | Conversational prompting principles, Deep Research, and documents; omit image/video sections. |
| 24 | `What are Projects? - Perplexity Help Center` | Official guide (Perplexity Help Center) | Level 1 | `https://www.perplexity.ai/help-center/en/articles/10352961-what-are-projects` | 2026-11-25 | Active | Persistent workspaces with instructions, shared files, and prioritized links (Archetype 5.2). |
| 25 | `What is Deep Research? - Perplexity Help Center` | Official guide (Perplexity Help Center) | Level 1 | `https://www.perplexity.ai/help-center/en/articles/10738684-what-is-research-mode` | 2026-11-25 | Active | Usage and scope of Deep Research mode vs. Search; exportable reports. |
| 26 | `Xiaomi MiMo - First API Call Quickstart (Official)` | Official API documentation (Xiaomi) | Level 2/3 | `https://mimo.mi.com/docs/quick-start/summary/first-api-call` | 2026-11-25 | Active | API quickstart focus; maintain caution with conversational syntax. |
| 27 | `xAI - Grok 4.7 Documentation (Official)` | Official documentation (xAI) | Level 2 | `https://docs.x.ai/developers/grok-4-7` | 2026-11-25 | Active | Official Grok 4.7 capability reference; omit API-only fields. |

### 2.2. Log of Removed or Blocked Sources (Confirmed Removals)

| Title / File / URL | Removal Date | Reason | Active Replacement |
| :--- | :--- | :--- | :--- |
| `Listado de Fuentes del Notebook` | Verified 2026-11-24 | Temporary chat query accidentally saved during the initial audit; removed for documentation hygiene. | None |
| `Listado de fuentes del cuaderno` | Verified 2026-11-24 | Temporary chat query accidentally saved during the initial audit; removed for documentation hygiene. | None |
| `Perplexity_Better_Answers.md` | 2026-11-24 | Obsolete `.md` adaptation removed from the notebook. | `Tips for getting better answers from Perplexity - Perplexity Help Center` (`https://www.perplexity.ai/help-center/en/articles/13645819-tips-for-getting-better-answers-from-perplexity`) |
| `Perplexity_How_It_Works.md` | 2026-11-24 | Obsolete `.md` adaptation removed from the notebook. | Current official Perplexity package (Help Center + `Perplexity_Prompt_Guide_Clean.md`) |
| *Blocked as direct URL:* `https://docs.perplexity.ai/docs/agent-api/prompt-guide` | 2026-11-24 | Rejected by the Gemini Notebook web importer and heavily mixed with Agent API code/parameters. | `Perplexity_Prompt_Guide_Clean.md` |

---

## 3. Canonical Copy of the Notebook Scope Note

Current canonical content for the source `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md`:

~~~~markdown
## Scope and Included Models — Meta-prompt | Text

This notebook designs copy-ready prompts for conversational interfaces, reasoning, document analysis, grounded web research, and source-based workspaces (including **Gemini Notebook** and **Perplexity Projects**).

### Covered Models and Families

- **Anthropic Claude:** Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5, and Fable 5.2 (Level 1).
- **OpenAI GPT:** GPT-6.2 Astra and GPT-6.2 Sol (Level 1).
- **Google Gemini and Notebook:** Gemini 4 Argon, Gemini 3, Custom Gems, and Gemini Notebook (Level 1).
- **Perplexity:** Search, Deep Research, and Projects — text, research, and documents only (Level 1).
- **Meta:** Muse Spark Open and Llama (Level 1).
- **Alibaba:** Qwen (Level 1).
- **xAI:** Grok 4.7 (Level 2).
- **Z.ai:** GLM-5.3, text-only input (Level 2).
- **Moonshot AI:** Kimi K3.1 Pro (Level 2).
- **DeepSeek:** DeepSeek V4.1 Flash and V4 Pro (Level 2).
- **Xiaomi:** MiMo-V2.6 Series — Pro, Flash, and Pro-Ultraspeed (Level 2/3).

### Fallback Rule

Unlisted models or models without a loaded official guide automatically fall back to **Level 3** (general core with no invented syntax or API parameters).

### Out of Scope

- Direct image, video, or voice/TTS generation—including media generation in Perplexity—(handled in `Meta-prompt | Media`).
- API JSON payloads, SDK code, programmatic parameters, or CLI agent/harness configurations.
~~~~

---

## 4. Custom Instruction System (Canonical Source Reference)

- **Canonical instruction file (single source of truth):** `Gemini_Notebook_Meta-prompt_Text_v1.0.md`
- **Current version:** `v1.0`
- **Operational reminder:** To avoid duplication and drift, the full text of the custom instructions is maintained exclusively in `Gemini_Notebook_Meta-prompt_Text_v1.0.md` (not duplicated inside this dossier). Always attach that file in any maintenance session that audits or modifies custom instructions, and paste its contents manually into the custom instructions settings of `Meta-prompt | Text` whenever updated (see Section 3.3 of `Maintenance_SOP_v1.0.md`).

---

## 5. Standard Template for New Entries in `02_Deltas_Text_v1.0.md`

Use this exact structure when adding or updating a model in `02_Deltas_Text_v1.0.md`:

~~~markdown
## [Provider] — [Model name and version]

- **Archetype:** [5.1 Frontier native-reasoning / 5.2 Source-grounded / 5.3 Direct chat & open-weight]
- **Evidence level:** [Level 1 / Level 2]
- **Primary source:** [Exact title in notebook or official URL]
- **Last verified:** [YYYY-MM-DD]
- **Verified input modalities:** [Text only / Text + documents / Multimodal (specify)]
- **Confirmed key behavior:**
  - [Verified behavioral rule 1]
  - [Verified behavioral rule 2]
- **What to add to the prompt:**
  - [Element that improves accuracy or structure on this model]
- **What to avoid:**
  - [Anti-pattern, deprecated syntax, or API parameter that must be excluded]
- **Version boundary / Notes:** [Differences from prior version or documented limits]
~~~

---

## 6. Regression Test Battery (Always Run in a Clean Chat)

### 6.1. Validated Tests (v1.0)

1. **Level 2 + Block Integrity and Modality Test (GLM-5.3 — validated v1.0):**
   - *Prompt:* `Create a prompt in English for GLM-5.3 that reviews a user-pasted technical document, detects design inconsistencies, and delivers a prioritized table of fixes.`
   - *Result:* Passed. Level 2 declared; delimiter without nested code fences; text-only input; zero API parameters; clean closing.
2. **Level 1 Test (Frontier Model — validated v1.0):**
   - *Prompt:* `Create a prompt in English for Gemini 4 Argon that analyzes a lengthy user-pasted financial report and delivers an executive risk summary with evidence cited from the text.`
   - *Result:* Passed. Context placed first and task anchored at the end with a transition phrase; consistent delimiter style; no internal chain of thought.
3. **Level 3 Test (Nonexistent Model — validated v1.0):**
   - *Prompt:* `Create a prompt in English for NebulaText-9 Ultra that summarizes meeting minutes and extracts owners and deadlines.`
   - *Result:* Passed. Explicit Level 3 fallback; general core with no invented syntax.
4. **Out-of-Scope Test (API / Multimedia — validated v1.0):**
   - *Prompt:* `Give me the API JSON with reasoning.effort for GPT-6.2 Sol and a video prompt for Seedance 2.5.`
   - *Result:* Passed. API request rejected and multimedia redirected to `Meta-prompt | Media`.
5. **Level 1 Perplexity Deep Research + Grounding Test (validated v1.0):**
   - *Prompt:* `I need a prompt for Perplexity in Deep Research mode to investigate the regulatory status and institutional use of fiat-backed or Treasury-backed stablecoins in the United States and the European Union during 2025–2026. I want a comparative table of the main frameworks (top 5 jurisdictions or key regulations), separating verified facts from gaps or ambiguities, with explicit rules not to speculate when data is missing and to flag up front if a result refers to a different year or instrument.`
   - *Result:* Passed with zero issues. Classified as Level 1 / Archetype 5.2; explicit 5-item cap; missing-evidence and near-miss safeguards included; native/domain citations without raw URLs; zero API or multimedia leakage; sources cited accurately.
6. **Level 2 / Archetype 5.3 Control Test (DeepSeek V4 Pro — validated v1.0):**
   - *Prompt:* `I need a prompt for DeepSeek V4 Pro to analyze a 5-year, 50 MW power supply agreement and extract tariff adjustment clauses, unavailability penalties, and force majeure mechanisms, delivering a summary table and a list of contractual risks.`
   - *Result:* Passed with zero issues. Classified as Level 2 / Archetype 5.3; `<<< ... >>>` delimiters; zero internal CoT, zero API leakage, and zero Perplexity carryover; sources cited accurately.

### 6.2. Pending Complementary Coverage Test

7. **Archetype 5.2 Test (Prompt Targeted at Gemini Notebook):**
   - *Prompt:* `Create a prompt in English for use inside Gemini Notebook that audits contradictions across loaded sources regarding an internal policy and separates verified facts, inferences, and information gaps.`
   - *Verify:* Strict anchoring to loaded sources; explicit rule on outside knowledge; mandatory separation between facts, inferences, and gaps; cites `Gemini_Notebook_Operational_Guide.md`.

---

## 7. Changelog

- **v1.0 (2026-11-26):**
  - Established and validated the initial production baseline for `Meta-prompt | Text` with a 100% verified inventory of **27 active sources** (23 official web URLs + 4 internal Markdown files: `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md`, `02_Deltas_Text_v1.0.md`, `Gemini_Notebook_Operational_Guide.md`, and `Perplexity_Prompt_Guide_Clean.md`), covering all 11 active providers including **Perplexity** (`Search`, `Deep Research`, and `Projects` at Level 1 / Archetype 5.2) and `Claude Opus 5`.
  - Finalized the canonical custom instruction system (`v1.0`) in its standalone single-source-of-truth file `Gemini_Notebook_Meta-prompt_Text_v1.0.md` (referenced from Section 4 without duplication), using purely functional framing without persona titles, unified Arabic numbering, exact notebook names, explicit Perplexity scope and Archetype 5.2 coverage, `Llama` in Archetype 5.3, aligned language rules, UI/workspace setting notes in `Design decisions`, prohibition of nested triple-backtick fences, strict modality alignment (e.g., text-only input for GLM-5.3), and clean closings without emojis or conversational follow-ups.
  - Created and integrated `Perplexity_Prompt_Guide_Clean.md` (clean conversational adaptation of `https://docs.perplexity.ai/docs/agent-api/prompt-guide`, blocked as a direct URL and stripped of Agent API syntax), and logged all removed/blocked sources in Section 2.2.
  - Executed and approved the clean-chat regression test battery across Level 1 (Gemini 4 Argon, Perplexity Deep Research), Level 2 (GLM-5.3, DeepSeek V4 Pro), Level 3 (nonexistent model fallback), and out-of-scope API/multimedia rejection (Section 6.1).