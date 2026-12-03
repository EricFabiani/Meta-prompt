# Maintenance Standard Operating Procedure (SOP) for Meta-prompt | Text and Meta-prompt | Media

- **Version:** 1.0
- **Release Date:** 2026-11-26
- **Scope:** Operation, scaling, and maintenance of the `Meta-prompt | Text` and `Meta-prompt | Media` notebooks in Gemini Notebook.

---

## 1. Purpose, Documentation Architecture, and Startup Protocol

This manual establishes the standard operating procedure (SOP) for auditing sources, adding or retiring models, updating behavioral deltas, modifying custom instructions, and validating changes without degrading notebook performance.

The core maintenance package consists of portable, self-contained Markdown (`.md`) files designed to be understood and executed by any modern LLM:

1. `Maintenance_SOP_v1.0.md` (this document): Shared rules for governance, conditional execution, auditing, and validation.
2. `Master_Dossier_Meta-prompt_Text_v1.0.md`: Source inventory, model catalog, reference to the canonical instruction file, delta template, regression tests, and changelog for `Meta-prompt | Text`.
3. `Master_Dossier_Meta-prompt_Media_v1.0.md`: Source inventory, catalog by modality, reference to the canonical instruction file, delta template, regression tests, and changelog for `Meta-prompt | Media`.
4. `Gemini_Notebook_Meta-prompt_Text_v1.0.md` and `Gemini_Notebook_Meta-prompt_Media_v1.0.md`: Standalone canonical custom instruction files (single source of truth for each notebook's custom instructions, without duplication inside the Master Dossiers).

### Startup Protocol for a New Session (for Any LLM)

To execute a maintenance task, the user must provide this manual alongside the master dossier of the target notebook (plus `02_Deltas_*_v1.0.md` when adding, updating, or retiring models or sources, and `Gemini_Notebook_Meta-prompt_*_v1.0.md` whenever auditing or modifying custom instructions). Before proposing or applying changes, the assistant LLM must confirm internally and briefly state:

1. Whether or not it has connected Gemini Notebook tools available in the current session (Section 3).
2. Which notebook will be modified and what the current verification date is.
3. Whether the change affects sources only or also the custom instruction system.

---

## 2. Notebook Assignment Criteria and Scope Boundaries

Each notebook operates in an isolated domain to prevent syntax, parameter, or style contamination between text models and media generators.

### 2.1. Meta-prompt | Text Notebook

- **Exact name:** `Meta-prompt | Text`
- **Reference URL:** `https://gemini.google.com/notebook/08f77446-1fef-46c1-9309-906067c14b0a`
- **Exclusively includes:**
  - Conversational text models and multimodal-input models used via chat (text, documents, images, audio, or video as context).
  - Frontier native-reasoning models operated in conversational interfaces.
  - Grounded web research and document-source-based workspaces, including **Gemini Notebook** and **Perplexity** (`Search`, `Deep Research`, and `Projects` strictly for text, research, and documents).
- **Editable structural sources inside the notebook:**
  - `01_Scope_and_Included_Models_Meta-prompt_Text_v1.0.md`
  - `02_Deltas_Text_v1.0.md`
  - `Gemini_Notebook_Operational_Guide.md`
  - Clean guides or local Markdown adaptations (`Perplexity_Prompt_Guide_Clean.md`, `*_Clean.md`).

### 2.2. Meta-prompt | Media Notebook

- **Exact name:** `Meta-prompt | Media`
- **Reference URL:** `https://gemini.google.com/notebook/7af5b972-6978-4e92-84b3-8d4c8c7d3e98`
- **Exclusively includes:**
  - Image generators and editors (conversational, multi-reference, and parametric).
  - Video generators and editors, multimodal motion (omni), reference-to-video, and video extension.
  - Expressive text-to-speech (TTS) and vocal direction systems.
- **Editable structural sources inside the notebook:**
  - `01_Scope_and_Included_Models_Meta-prompt_Media_v1.0.md`
  - `02_Deltas_Media_v1.0.md`
  - Clean guides or local Markdown adaptations (`*_Clean.md`, `Seedance_*_Prompt_Guide.md`, etc.).

### 2.3. Mandatory Exclusions Across Both Notebooks

The following are out of scope in both notebooks:

- API JSON payloads, SDK code, batch scripts, and API-only parameters (for example, `reasoning.effort`, `thinking_level`, `max_tokens`, caching headers, or server flags).
- Autonomous CLI agent configurations, code harnesses (`AGENTS.md`, JSON tool-calling schemas), or programmatic pipelines.
- Direct execution of the user's task: the notebooks design the copyable prompt; they do not perform the final task.

When an official vendor guide mixes prompting rules with API parameters, extract only the conversational principles, documented inline syntax, and user interface (UI) controls.

---

## 3. Portability Rules and Conditional Execution

This procedure is written to be agnostic to the model executing it. When starting an update, the assistant LLM must evaluate its available capabilities in the current session and follow the corresponding workflow.

### 3.1. Operation with Connected Gemini Notebook Tools

If the assistant (for example, Gemini on a surface with active integration) has direct tools to manage Gemini Notebook notebooks:

1. Locate the notebook by its exact name (`Meta-prompt | Text` or `Meta-prompt | Media`) and list its active sources before editing.
2. Directly execute the creation, text content updates, or renaming of sources within the notebook.
3. Request explicit user confirmation before executing any source deletion.
4. Do not modify the notebook's name to list models; keep the short title and update the catalog exclusively in the `01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md` source.

### 3.2. Operation Without Connected Tools (Any LLM)

If the assistant does not have direct access to Gemini Notebook tools:

1. Audit the sources or texts provided by the user (or consulted via verifiable web search, without fabricating URLs or titles).
2. Deliver complete, updated, copy-and-paste-ready blocks for the affected sources (`01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md`, `02_Deltas_*_v1.0.md`, `.md` adaptations), clearly indicating which source to create, replace, or delete in the Gemini Notebook interface.
3. Deliver the complete updated versions of any affected local governance/reference files (`Gemini_Notebook_Meta-prompt_*_v1.0.md`, Master Dossier, etc.) for the user to save locally.

### 3.3. Mandatory Pause for Manual Instruction Pasting

Even when the assistant has direct access to Gemini Notebook tools, the notebook's **custom instructions** cannot be modified automatically via tools (just like visual UI settings).

For this reason, whenever an update modifies either of the two instruction systems, the assistant must strictly follow this sequence and pause before validating:

1. **First — Sources:** Apply or deliver all source changes (`01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md`, `02_Deltas_*_v1.0.md`, official guides, and deletions) and confirm that new sources appear as processed and active.
2. **Second — Manual paste pause:** Halt the workflow, deliver the full text of the updated instruction system (in a clean block ready to copy), and explicitly indicate to the user which notebook to paste it into (`Meta-prompt | Text` or `Meta-prompt | Media`).
3. **Third — Confirmation:** Wait for the user to confirm that the new instructions have been saved in the notebook settings.
4. **Fourth — Validation:** Only after that confirmation, deliver and review the regression tests executed in a clean chat within the notebook.
5. **Fifth — Documentation closeout:** Deliver the complete updated canonical instruction file (`Gemini_Notebook_Meta-prompt_Text_v1.0.md` or `Gemini_Notebook_Meta-prompt_Media_v1.0.md`) and record the change in the corresponding master dossier changelog.

---

## 4. Evidence Levels, Conflict Resolution, and Source Auditing

### 4.1. Criteria for Assigning Level 1, Level 2, and Level 3

- **Level 1:** Current official vendor prompting documentation exists for the requested model or version (loaded in the notebook) or a verified entry backed by an official guide exists in `02_Deltas_*_v1.0.md`. Allows applying the archetype plus model-specific rules and syntax.
- **Level 2:** Only official capabilities/API documentation, a family guide, a prior-version guide, or an explicitly labeled secondary guide exists. Allows applying the archetype and documented capabilities, omitting unverified flags or syntax and declaring the limitation outside the prompt.
- **Level 3:** Model or version undocumented in the notebook sources. Apply exclusively the general core or modality archetype; importing proprietary syntax, tags, or parameters from other engines is strictly prohibited.

### 4.2. Source Conflict Resolution

- When two sources contradict each other, the most recent and version-specific official source for the requested model takes precedence.
- Never turn conditional advice from a guide into a universal obligation.
- Never hardcode a version name in the instructions as "the latest".

### 4.3. Source Ingestion and Quality Control Checklist

Before approving any new source (especially HTML web links):

1. **Authority:** Prioritize official documentation from the model vendor or provider. Explicitly label any secondary or community source and use it only in the absence of an official guide.
2. **Integrity of ingested text:** Verify the actual content indexed in the notebook. If a dynamically loaded page only captured sidebars, headers, or footers (empty or noisy HTML), delete the URL and replace it with a clean Markdown adaptation (`*_Clean.md`).
3. **API separation:** Confirm that operational rules useful for chat or UI are summarized in `02_Deltas_*_v1.0.md` without carrying over programmatic syntax.
4. **Currency and version boundary:** Record the verification date and do not assume that syntax, reference limits, or parameters from an earlier version automatically transfer to a later version.
5. **No duplication:** Avoid keeping two equivalent sources with different dates; when incorporating a newer guide that replaces an older one, retire the obsolete source or clearly document the version boundary.

### 4.4. Mandatory Format for Local Markdown Adaptations

When an official page cannot be imported directly as a URL (due to dynamic rendering, a different original language, or excessive API noise), create a clean `.md` file with the following metadata at the top:

~~~markdown
### [Model and guide name] — Notebook source
- **Publisher:** [Publisher]
- **Official source:** [Verified canonical URL]
- **Retrieved:** [YYYY-MM-DD]
- **Document type:** [Structured adaptation / Clean summary of official guide]
~~~

---

## 5. Standard Update Procedures

### 5.1. Adding a New Model or Version

1. **Classify domain and evidence:** Determine whether it belongs to `Meta-prompt | Text` or `Meta-prompt | Media`, and verify in official sources whether it qualifies for Level 1, Level 2, or Level 3.
2. **Incorporate primary sources:** Load the official guide (or its clean `.md` adaptation after passing the Section 4.3 checklist).
3. **Update `02_Deltas_*_v1.0.md`:** Add a new entry following the template defined in the notebook's master dossier.
4. **Update the scope note:** Add the model and its level to `01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md`.
5. **Evaluate impact on instructions:** Check whether the new model introduces a new archetype or requires a cross-cutting rule in the instruction system. If not necessary, do not touch the instructions. If necessary, Section 3.3 must be applied.
6. **Validate and log:** Run at least one test in a clean chat for the new model and update the master dossier (inventory, catalog, and changelog).

### 5.2. Updating an Existing Model or Fixing Deviations

1. **Diagnose the root cause:** Distinguish between:
   - History carryover (the issue disappears in a clean chat; does not require editing instructions).
   - Outdated or noisy source (requires refreshing or replacing the source and adjusting `02_Deltas_*_v1.0.md`).
   - Ambiguous or weak rule in instructions (requires a targeted adjustment in the instruction system).
2. **Apply the minimal fix:** Modify sources first (`02_Deltas_*_v1.0.md`, official guide, and `01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md` if the level changed). Edit the instructions only if the change is structural or cross-cutting.
3. **Execute manual paste pause (if applicable):** Follow Section 3.3 before testing.
4. **Revalidate in a clean chat:** Repeat the exact case that failed plus a control test on another model to rule out regressions.

### 5.3. Retiring or Deprecating a Source or Model

1. Confirm that the model was retired, superseded with no active use, or that the source is empty/corrupted.
2. Remove or mark the model as deprecated in `01_Scope_and_Included_Models_Meta-prompt_*_v1.0.md` and in `02_Deltas_*_v1.0.md` (indicating the recommended replacement if one exists).
3. Delete the source in Gemini Notebook (always with prior user confirmation).
4. Document the removal and its reason in the master dossier changelog (including the reason if it was due to empty HTML, to prevent re-importing the same URL).

### 5.4. Modifying the Instruction Systems

1. Always start from the standalone canonical instruction file (`Gemini_Notebook_Meta-prompt_Text_v1.0.md` or `Gemini_Notebook_Meta-prompt_Media_v1.0.md`) referenced in Section 4 of the corresponding master dossier.
2. Apply surgical edits without altering Arabic numbering or breaking alignment between sections.
3. Verify that no hardcoded mentions of versions as "the latest" and no contradictory rules between sections are introduced.
4. Execute the mandatory manual paste pause (Section 3.3), validate in a clean chat, deliver the updated canonical instruction file, and log the change in the master dossier changelog.

---

## 6. Format and Hygiene Invariants

Any edit to the instruction systems or to `02_Deltas_*_v1.0.md` files must preserve these test-verified invariants:

1. **Unified Arabic numbering:** Use Arabic numerals (`1.`, `2.`, `5.1.`) exclusively in the instructions for both notebooks.
2. **Copyable block integrity:** Prohibit internal triple-backtick fences inside the generated prompt. To delimit user-pasted text, require XML tags, `<<< ... >>>`, or bracketed placeholders.
3. **Strict modality compliance:** Input placeholders must match the verified modalities of the target model (for example, do not request images in text-only models).
4. **Language control:** The generated prompt must be delivered in the language of the user's request, unless another language is explicitly requested or required by the target model's documentation (for example, English in MiniMax H3).
5. **Zero script or parameter fabrication:** Use editable placeholders (such as `[INSERT DIALOGUE]` or `[REFERENCE ROLE]`) when user content is missing; never invent parameters, flags, or proprietary syntax.
6. **Zero exposure of internal chain of thought:** Never ask the target model to reveal or reproduce its internal reasoning; ask for conclusions, evidence, or verifications instead.
7. **Separation of UI controls:** In `Meta-prompt | Media`, keep settings that belong to the generator's interface outside the prompt (duration, resolution, aspect ratio, reference slots, sustained voice style).
8. **Clean closing:** Output from both notebooks must end exactly at the applied-sources section, with no conversational closings, follow-up offers, or emojis.

---

## 7. Validation Protocol and Regression Testing

Every significant modification (new key source, change to `02_Deltas_*_v1.0.md`, or instruction edit) must be validated under these rules:

1. **Clean chat rule:** Run every validation test in a new notebook thread. Never evaluate changes in a thread with prior history from the same or another model, as conversational context can carry over prior language, formatting, or closings.
2. **Minimum coverage per change:**
   - **Single-model change:** 1 targeted test for that model + 1 control test (if instructions were modified).
   - **Structural instruction change:** 3-level test battery (documented Level 1, partial/API Level 2, and nonexistent Level 3 model) + 1 out-of-scope rejection test, all in clean chats.
3. **Pass criteria (all mandatory):**
   - Correct classification (target, archetype/modality, and exact Level 1, 2, or 3).
   - Copyable block intact, self-contained, and free of internal fences or API syntax.
   - Adherence to language, model modalities, and editable placeholders.
   - Zero syntax mixing across different providers and proper rejection of out-of-scope requests.
   - Sources cited accurately outside the block and clean closing with no emojis or extra text.
4. **Rejection criterion:** If any of the points above fail in a clean chat, the change is not considered closed; diagnose it per Section 5.2 and retest.

---

## 8. Maintenance Cadence

- **Event-driven (priority):** Upon the release of a major version of an active model, upon publication of an official prompting guide for a model currently at Level 2, or upon detection of two recurring failures in a clean chat.
- **Periodic review (monthly):** Audit verification dates in both master dossiers, review whether any `*_Clean.md` guide or official URL requires updating, and purge obsolete sources.