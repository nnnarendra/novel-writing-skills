<p align="center">
  <img src="assets/novel-writing-skills-banner.svg" alt="Novel Writing Skills — Swiss Modernism 2.0 Banner" width="100%" />
</p>

# Novel Writing Skills

**Author:** [Naren (@nnnarendra)](https://github.com/nnnarendra)

A structured, production-ready collection of **AI Agent Skills (`SKILL.md`)** for planning, drafting, editing, reviewing, and publishing novels and web novels.

Available in **English** (`novel-wrt-en/` — primary) and **Indonesian** (`novel-wrt-id/` unified & `novel-wrt-id-modular/` modular), featuring natural prose standards, anti-AI-slop hygiene, continuity tracking, and platform-specific publishing workflows.

---

## Repository Structure

| Folder | Language | Format | Description |
| :--- | :--- | :--- | :--- |
| **`novel-wrt-en/`** | **English** | 10 Unified Skills *(Primary)* | Complete English novel & web-novel writing suite (US/UK conventions, Royal Road, KDP, traditional querying). |
| **`novel-wrt-id/`** | **Indonesian** | 10 Unified Skills *(Primary ID)* | Consolidated Indonesian novel & web-novel suite (EYD V, 1,100–2,000 words/chapter, local & global platforms). |
| **`novel-wrt-id-modular/`** | **Indonesian** | 65 Modular Skills *(Granular)* | Optional single-purpose Indonesian skills for selective or lightweight loading. |

---

## The 10 Unified Skills (`novel-wrt-en` & `novel-wrt-id`)

| # | Skill | Scope |
| :--- | :--- | :--- |
| 01 | **`human-novel-writing`** | Natural, AI-free prose standards, StoryScope macro narrative geometry, quantitative AI-tell scanning, style sheets, line editing, and natural idiom/slang. |
| 02 | **`novel-planning`** | Ideation, premise workshopping, titles, opening hooks, outlining, and plot architecture. |
| 03 | **`character-and-world`** | Character design & management, anti-cliché naming (Contemporary, East Asian, Western Fantasy), worldbuilding, protagonist edges, and research. |
| 04 | **`chapter-drafting`** | Chapter & scene drafting, discovery drafting, prose expansion, co-writing, and model-agnostic external API/chat handoff. |
| 05 | **`dialogue-and-emotion`** | Natural dialogue & subtext, emotional rendering, intimacy guardrails, warmth, hooks/cliffhangers, and payoff beats. |
| 06 | **`genre-and-adaptation`** | Genre conventions, fanfiction, interactive fiction, verse, screenwriting/Fountain, cross-media adaptation, and market trends. |
| 07 | **`revision-and-continuity`** | Continuity auditing, series tracking, chapter revision, proofreading, canon memory, and story CLI maintenance. |
| 08 | **`editorial-and-review`** | Editorial review, simulated reader panels, feedback triage, annotations, reference deconstruction, and theme craft. |
| 09 | **`publishing-and-submission`** | Manuscript finalization, querying/submissions, formatting, ISBN/print/ebook publishing, and localization. |
| 10 | **`novel-orchestrator`** | End-to-end novel workflow orchestration, project initialization, author coaching, and model task routing. |

---

## Installation for AI Agents

Clone this repository first:

```bash
git clone https://github.com/nnnarendra/novel-writing-skills.git
cd novel-writing-skills
```

Choose your preferred suite (`novel-wrt-en` for English, `novel-wrt-id` for Indonesian unified, or `novel-wrt-id-modular` for selective modular loading) and copy its subfolders into your AI agent's skills directory:

### 1. Antigravity
- **Global:** `~/.gemini/config/skills/` (Windows: `%USERPROFILE%\.gemini\config\skills\`)
- **Workspace:** `<your-project>/.gemini/skills/`

### 2. Claude Code
- **Global:** `~/.claude/skills/`
- **Project:** `<your-project>/.claude/skills/`

### 3. OpenAI Codex CLI
- **Global:** `~/.codex/skills/`
- **Project:** `<your-project>/.agents/skills/`

### 4. Cursor
- **Project:** `<your-project>/.cursor/skills/` (or `.agents/skills/`)

### 5. Windsurf / Cline / OpenCode
- **Windsurf:** `<your-project>/.windsurf/skills/`
- **Cline:** `<your-project>/.clinerules/skills/`
- **OpenCode:** `~/.config/opencode/skills/` or `<your-project>/.opencode/skills/`

### 6. GitHub Copilot (VS Code)
- **Project:** `<your-project>/.github/skills/`

---

## Usage Examples

Once installed, invoke a skill directly by name or describe what you need in natural language:

### Planning & Worldbuilding
- **Premise & Outline:** *"Use `novel-planning` to turn this idea into a 3-act premise, 30-chapter outline, and opening hook for a dark fantasy web novel."*
- **Characters & Naming:** *"Use `character-and-world` to build a 4-person cast with distinct speech profiles and grounded Western fantasy names (no AI clichés)."*
- **World Rules:** *"Use `character-and-world` to design a hard magic system with clear costs, faction politics, and a chapter-by-chapter world-state tracker."*

### Drafting & Dialogue
- **Chapter Drafting:** *"Use `chapter-drafting` to write Chapter 4 (~2,000 words) from Elena's POV based on our outline, ending on a sharp cliffhanger."*
- **Dialogue & Emotion:** *"Use `dialogue-and-emotion` to rewrite this argument scene with stronger subtext, natural action beats, and zero `-ly` adverbs or said-bookisms."*

### Polishing, Continuity & Review
- **Anti-AI Prose Audit:** *"Run `human-novel-writing` on Chapter 1–3 to scan for AI tells, fix tricolons and filter words, and build a project `style-sheet.md`."*
- **Continuity Check:** *"Use `revision-and-continuity` to audit Chapters 1–10 for timeline errors, character knowledge leaks, and unresolved foreshadowing."*
- **Reader Panel & Critique:** *"Use `editorial-and-review` to simulate a 4-reader panel on my opening 3 chapters and triage what needs fixing first."*

### Publishing & Indonesian Workflow
- **Query & KDP Prep:** *"Use `publishing-and-submission` to draft a literary agent query letter, 1-page synopsis, and KDP blurb."*
- **Indonesian Web Novel:** *"Gunakan `novel-wrt-id` (`human-novel-writing` + `chapter-drafting`) untuk menulis Bab 1 novel fantasi/urban (1.500 kata) sesuai kaidah EYD V tanpa gaya terjemahan kaku."*

---

## Sample Outputs

<details>
<summary><strong>1. English Prose — Before vs. After (<code>human-novel-writing</code> + <code>dialogue-and-emotion</code>)</strong></summary>

**Before (Typical AI Slop — tricolons, filter words, `-ly` adverbs, said-bookisms):**
> Kaelen Shadowbane felt a cold, sharp, and unforgiving dread wash over him as he watched the rain fall. "You shouldn't have come here," he hissed menacingly, his eyes glinting coldly in the dim light. He slowly reached for his sword, silently wondering if this was the end.

**After (`human-novel-writing` + `dialogue-and-emotion`):**
> Rain hammered the slate roof, drowning out the alley below. Gareth kept his hand near his belt, thumb resting on the scuffed pommel.
>
> "You're three days late," he said.
>
> Maren didn't look up from the ledger. "The river bridge washed out at Duskford. Unless you wanted me to swim."

</details>

<details>
<summary><strong>2. Indonesian Prose — Before vs. After (<code>novel-wrt-id</code> / <code>human-novel-writing</code>)</strong></summary>

**Before (AI Translationese & Klise):**
> Raka Pratama mendengus dingin seraya menatap pria itu dengan tatapan tajam, dingin, dan tanpa ampun. Hatinya berdesir tegang ketika menyadari bahwa surat itu membuka fakta telanjang tentang pengkhianatan tersebut. *"Apakah ini akhir dari segalanya?"* batinnya dalam beberapa langkah terukur.

**After (`novel-wrt-id` / `human-novel-writing`):**
> Bagas meletakkan amplop cokelat itu di atas meja, tepat di samping cangkir kopi yang sudah dingin. Tangannya tidak bergetar, meski bahunya menegang sejak dua menit lalu.
>
> "Jadi," katanya pelan, "kau sudah tahu dari awal?"
>
> Hendra hanya melirik amplop itu sekilas lalu menyandarkan punggung ke kursi. *'Dia menggertak. Belum ada bukti di tangannya.'*

</details>

<details>
<summary><strong>3. Structured Character &amp; Speech Profile (<code>character-and-world</code>)</strong></summary>

```markdown
### Character: Gareth Holt (Western Fantasy — Border Garrison Quartermaster)
- **Role:** Pragmatic deuteragonist / reluctant ally
- **Core Flaw:** Measures loyalty strictly in ledgers and owed debts; refuses to trust promises without collateral.
- **Naming Note:** Avoided generic AI fantasy clichés (*Kaelen Shadowbane, Riven Ashborne*).

#### Speech Profile (`voice_profile`)
- **Cadence:** Short, clipped sentences; drops pleasantries when tired.
- **Voice Words:** *tally, margin, owed, cold iron, half-measure*
- **Voice Avoid:** *destiny, honor-bound, behold, my dear friend*
- **Dialogue Habit:** Answers emotional pleas with practical logistics or numbers.
```

</details>

---

## License

MIT License — maintained by [Naren (@nnnarendra)](https://github.com/nnnarendra).
