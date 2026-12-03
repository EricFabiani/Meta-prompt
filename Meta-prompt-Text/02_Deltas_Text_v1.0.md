### Master behavioral deltas: text and reasoning models.

- **Last verified:** 2026-11-26
- **Purpose:** Concise, verified behavioral deltas for the 11 active text, reasoning, and source-grounded web research providers in this notebook. Supplements loaded official guides and covers API-only providers without introducing programmatic syntax into chat prompts.

---

#### Anthropic Claude (Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5, Fable 5.2).

- **Archetype:** 5.1 Frontier native-reasoning (Level 1 — official guides loaded).
- **Primary sources:** `Claude Prompting Best Practices (Official)`, `Prompting Claude Opus 5.5 (Official)`, `Prompting Claude Opus 5 (Official)`, `Prompting Claude Sonnet 5.5 (Official)`, `Prompting Claude Haiku 5.5 (Official)`, `Prompting Claude Fable 5.2 (Official)`.
- **What to add:**
  - Define the desired outcome, acceptance criteria, and clear completion conditions for long tasks so the model finishes rather than stopping early.
  - Clearly delimit user-pasted text or untrusted inputs so the model treats pasted material as data rather than instructions (Opus 5.5).
  - Request brief user-facing progress updates or plain-language final reports when needed on long tasks (Opus 5.5 / Fable 5.2).
- **What to avoid:**
  - Ritual thinking phrases ("think hard", "think carefully", "answer directly without deliberating"); effort/UI mode controls depth instead.
  - Asking the model to write out or reproduce its internal reasoning in the response text (risks `reasoning_extraction` safeguard refusals).
  - Legacy self-verification boilerplate on Opus 5 / 5.5 (can trigger over-verification and unnecessary latency).
  - Rigid sentence/word-count micro-rules (e.g., "20 words or fewer per sentence"), which produce choppy prose on Fable 5.2.
  - Accumulated cautious rules or standing delegation instructions carried over from older models.

---

#### OpenAI GPT (GPT-6.2 Astra and GPT-6.2 Sol).

- **Archetype:** 5.1 Frontier native-reasoning (Level 1 — official guides loaded).
- **Primary sources:** `OpenAI - Using GPT-6.2 Model Guidance (Official)`, `OpenAI - Rethinking Skills and Prompts for GPT-6 Astra (Official)`, `ChatGPT Learn - Prompting (Official)`.
- **What to add:**
  - State the desired outcome before the method and define upfront what "done" means.
  - Explicitly grant permission to make reasonable, reversible assumptions and finish work without routine confirmation pauses; reserve confirmation strictly for destructive, irreversible, or consequential actions.
  - Calibrate writing depth and structure for the actual audience.
- **What to avoid:**
  - Legacy aggressive brevity commands ("be extremely concise"): GPT-6.2 Astra and Sol are concise and direct by default, so harsh brevity mandates clip useful context.
  - Hyper-defensive scaffolding, repetitive rules, or step-by-step procedural micro-management.
  - Prescribing API-only parameters (`reasoning.effort`, Responses API fields) in chat prompts.

---

#### Google Gemini (Gemini 4 Argon, Gemini 3, Custom Gems).

- **Archetype:** 5.1 Frontier native-reasoning (Level 1 — official guides loaded).
- **Primary sources:** `Google AI Studio - Gemini 4 Argon Developer Guide (Official)`, `Google - Gemini Prompt Design Strategies (Official)`, `Google - Tips for Creating Custom Gems (Official)`.
- **What to add:**
  - For complex long runs on Gemini 4 Argon, align upfront on measurable goals, milestones, and edge cases; ask the model to surface clarifying questions before executing end-to-end.
  - For long contexts, place all source documents or data first and anchor the task at the very end with a transition phrase (e.g., "Based on the information above...").
  - Use one consistent delimiter style per prompt (either Markdown headings or XML tags—never mix both).
  - Request detail or a conversational style explicitly when needed (Gemini 3/4 default to direct, efficient output).
  - Reference multimodal inputs (text, images, audio, video) coherently; supply 1–2 concrete visual references when aiming for a specific design style.
- **What to avoid:**
  - Asking the model to expose internal reasoning steps.
  - Legacy sampling controls (`temperature`, `top_p`, `top_k`), which are ignored/deprecated in Gemini 3.6+ and Gemini 4, or API-only `thinking_level` fields in chat prompts.
  - Treating Custom Gems components (persona, task, context, format) as mandatory boilerplate when unnecessary.

---

#### Perplexity (Search, Deep Research, and Projects).

- **Archetype:** 5.2 Source-grounded workspaces — web research, Deep Research, and Projects (Level 1 — official guides loaded).
- **Primary sources:** `Tips for getting better answers from Perplexity - Perplexity Help Center` (`https://www.perplexity.ai/help-center/en/articles/13645819-tips-for-getting-better-answers-from-perplexity`), `What is Deep Research? - Perplexity Help Center` (`https://www.perplexity.ai/help-center/en/articles/10738684-what-is-research-mode`), `What are Projects? - Perplexity Help Center` (`https://www.perplexity.ai/help-center/en/articles/10352961-what-are-projects`), and `Perplexity_Prompt_Guide_Clean.md`.
- **What to add:**
  - Use specific, descriptive natural language with the exact domain vocabulary expected on authoritative pages, plus brief disambiguating context for ambiguous terms.
  - State the exact scope (timeframe, geography, evaluation criteria) and cap result counts explicitly whenever requesting a list (e.g., "top 5").
  - Include explicit grounding rules for high-stakes queries: grant permission to state when searches return no relevant results instead of speculating, and require up-front disclosure of near-misses (different year, parent vs. subsidiary, similar product).
  - For **Projects**, keep persistent instructions concise (role, audience, tone, formatting, and grounding rules) and place query-specific framing in individual prompts; note UI-level source scoping (uploaded files, prioritized links, or `Deep Research` mode) outside the prompt when strict domain filtering is required.
  - Specify exact deliverable structure (summary, comparison table, structured report, or document format such as Markdown, PDF, DOCX, PPTX, or XLSX).
- **What to avoid:**
  - Vague single-word queries without scope or output format, or micro-managing built-in search query construction.
  - Asking the model to type out full raw URLs inside prose (rely on native citations, or request inline domain attribution such as `(reuters.com)` when needed).
  - Relying exclusively on prose to enforce hard domain/source restrictions across multi-step searches without noting UI/Project configuration.
  - Hardcoding underlying LLM model names inside the prompt, inserting Agent API parameters (`effort`, `max_steps`, `response_format`, `web_search` filters, `tools_disabled`), or generating image/video prompts here (redirect media generation to `Meta-prompt | Media`).

---

#### Meta Muse (Muse Spark Open and Llama).

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (Level 1 — official guides loaded; native always-on reasoning on Muse Spark Open).
- **Primary sources:** `Meta AI - Muse Spark Open Prompting (Official)`, `Meta AI - Llama Prompt Engineering Guide (Official)`.
- **What to add:**
  - Place critical, always-hold rules at the very beginning of the prompt (Muse Spark Open pays highest attention to the start).
  - For complex analytical or decision tasks, structure prompts clearly: Role, Objective, Priority rules (with tie-breakers), Scope check, Decision procedure, Output format, and Completion/Stop condition.
  - Account for native always-on reasoning (reasoning cannot be disabled on Muse Spark Open).
- **What to avoid:**
  - Attempting to turn off reasoning via prompt phrases.
  - Inserting API/server-only syntax (`reasoning_effort`, chat-template delimiters like `<|start|>`, or server flags) into conversational prompts.

---

#### Alibaba Qwen.

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (Level 1 — official guide loaded).
- **Primary source:** `Alibaba Cloud - Qwen Prompt Engineering Guide (Official)`.
- **What to add:**
  - Combine a clear objective with only the useful parts of context, style, tone, audience, and response format.
  - Use examples, delimiters, or explicit output schemas when they materially tighten control.
- **What to avoid:**
  - Requesting visible chain of thought (request conclusions, evidence, checks, or brief justification instead).
  - Ritual phrases attempting to toggle UI thinking modes.

---

#### xAI Grok (Grok 4.7).

- **Archetype:** 5.1 Frontier native-reasoning (Level 2 — official capability/API doc only; no official conversational prompting guide).
- **Primary source:** `xAI - Grok 4.7 Documentation (Official)` (`https://docs.x.ai/developers/grok-4-7`).
- **Verified capabilities:** 500K context window; text and image input, text output; native reasoning (low, medium, high default, xhigh); web search and X search tools where exposed by the surface.
- **What to add:**
  - Explicitly state when current web or public X content is required, specify topic/time scope, and request verifiable links when accuracy matters.
  - State the desired tone explicitly rather than relying on the interface's default personality.
- **What to avoid:**
  - Ritual CoT phrases ("think step by step") and API-only fields (`prompt_cache_key`, headers).
  - Requesting image or video generation inside Grok text chat (use Grok Imagine in `Meta-prompt | Media`).

---

#### Z.ai GLM (GLM-5.3).

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (Level 2 — official technical/migration doc only; no official conversational prompting guide).
- **Primary source:** `https://docs.z.ai/guides/llm/glm-5.3` (verified 2026-11-23).
- **Verified behavior:** Text-only input; 1M context window, 128K max output; reasoning is **always enabled** (disabling reasoning is no longer supported). Post-trained to take end-to-end ownership of complex software engineering, long-horizon tasks, and cybersecurity analysis rather than relying on step-by-step user supervision.
- **What to add:**
  - Provide clear end-to-end objectives, constraints, and verifiable completion criteria without micro-managing intermediate steps.
- **What to avoid:**
  - Trying to disable reasoning via prompt phrasing; assuming image/video input on GLM-5.3; inserting API parameters (`thinking.type`, `reasoning_effort`).

---

#### Moonshot AI Kimi (Kimi K3.1 Pro).

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (Level 2 — basic user guide + API quickstart; no full conversational prompting guide for K3.1 Pro).
- **Primary sources:** `Kimi Help Center - What Is a Prompt (Official)` and `https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart` (verified 2026-11-23).
- **Verified behavior:** 1M context window; supports vision input (images and video); **thinking mode is always enabled** and cannot be turned off. Documented strengths in coding, 3D modeling/design (including **3D Make** on kimi.com and the Kimi app), and end-to-end financial research over documents.
- **What to add:**
  - Combine a concrete task with necessary role/context and explicit output requirements; clearly specify how supplied files, images, or videos should be used.
- **What to avoid:**
  - Asking the model to turn off chain-of-thought; inserting API-only syntax (`reasoning_effort`, `partial=True`, `ms://` file URIs, Formula tool syntax). Note: official docs mark API web search as under update; do not assume live web search unless confirmed in the user's interface.

---

#### DeepSeek (DeepSeek V4.1 Flash and V4 Pro).

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (Level 2 — official API overview only; no official conversational prompting guide).
- **Primary source:** `DeepSeek API Docs - Overview (Official)` (`https://api-docs.deepseek.com/`).
- **Verified status:** Documented models (verified 2026-11-23) include `deepseek-flash` (served by DeepSeek-V4.1-Flash) and `deepseek-v4-pro`, with reasoning support in the API. Conversational input modalities are not explicitly specified in this delta or the loaded API overview; default to text placeholders unless the user confirms multimodal input in their interface. No official conversational prompting guide is loaded.
- **Action:** Apply the General Design Core + Archetype 5.3 (Direct chat, open-weight, and API-documented families); do not invent DeepSeek-specific syntax or ritual phrases to toggle thinking modes.

---

#### Xiaomi MiMo (MiMo-V2.6 Series).

- **Archetype:** 5.3 Direct chat, open-weight, and API-documented families (declare **Level 2** when applying only documented quickstart behavior such as explicit date/identity context; declare **Level 3** when conversational prompting rules or syntax beyond the quickstart are required).
- **Primary source:** `Xiaomi MiMo - First API Call Quickstart (Official)` (`https://mimo.mi.com/docs/quick-start/summary/first-api-call`).
- **Verified status:** Omni-modal reasoning family (MiMo-V2.6-Pro, MiMo-V2.6-Flash, MiMo-V2.6-Pro-Ultraspeed). Official documentation provides only a minimal identity/date system prompt example.
- **Action:** Apply the General Design Core + Archetype 5.3 (or General Design Core alone under Level 3 fallback); include the current date explicitly for time-sensitive requests; do not invent MiMo-specific rules or API syntax.