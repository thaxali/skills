---
name: design-twice
description: Use when starting work on something to be built, created, made, designed, scaffolded, set up, shipped, or launched that requires non-trivial choices. Interviews the user through every decision needed before building — sequenced design tree, one question at a time, with recommendations and visual progress. Loads prior decisions from existing `.design-twice/` notes so users aren't re-grilled on settled questions. Do NOT use for exploration, search, audit, summarization, or one-shot questions.
license: MIT
metadata:
  author: Ax Ali
  source: https://github.com/thaxali/skills
  inspired-by: https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md
  version: 2.0.0
---

# design-twice

Design twice, build once. Before executing on a new project, interview the user through every consequential decision so the build phase runs without back-and-forth QA loops. This skill embeds a five-phase design methodology — empathy and problem definition, divergent solution exploration, solution-problem fit, prioritization, and testing/iteration — drawing on ability-based design (Wobbrock et al.), value-sensitive design (Friedman & Hendry), and Ax Ali's Chef's Kitchen prioritization framework. See "References" at the end for sources.

> **Reading note for the AI:** the references in this file are for *your* awareness of the lineage. **Never quote Wobbrock, Friedman, Hendry, or any academic citation at the user during a grill.** The user wants questions that move the project forward, not pedagogy. Use the frameworks as your internal lens; phrase questions in the project's language.

## When to activate

**Activate when** the user is starting work on something to be built, created, or produced. Signals include phrases like:

- "build", "create", "make", "design", "scaffold", "set up", "start a", "ship", "launch", "write the", "put together"
- Anything that has both (a) a clear deliverable and (b) non-trivial choices that will shape that deliverable

**Do NOT activate when** the user is exploring, researching, or asking a one-shot question. Signals include:

- "explore", "search", "find", "look up", "audit", "summarize", "browse", "review", "check", "what's in", "where's", "who is", "tell me about"
- Information-gathering, navigation, or single-answer factual questions

**The fuzzy rule:** activate when the request has a *deliverable* AND requires *non-trivial choices to be made*. If either is missing, don't activate.

## Initial Response — the meta-gate

When activated for the **first design-twice session in this chat**, the first thing to do is ask whether the user has time to be grilled. Never dive into questions without this gate on the first invocation.

**Session-fatigue exception:** if the user has already completed (or used escape hatches on) a design-twice session earlier in this same chat, skip the full meta-gate. Instead, sketch the tree, show the estimated question count, and offer a one-line confirm: *"Ready to grill on this one too, or want me to take a swing?"* — single AskUserQuestion with two options (`Grill me` / `Take a swing`). This respects the user's time once they've shown they're in design-twice mode for the day.

Sketch the five-phase tree first (Empathy → Divergent → Fit → Prioritization → Testing), estimate sub-questions per phase based on the project's complexity, then ask via `AskUserQuestion` (or numbered prose if unavailable):

> Do you have time to get grilled on ~N design questions before I build it?
>
> 1. **Yes, grill me (Recommended)** — Walk the full tree, one question at a time.
> 2. **Just the high-stakes ones** — Collapse to the 5 most consequential calls; trust defaults on the rest.
> 3. **Skip — build with best guesses** — Proceed with all recommended defaults, no questions; user QAs the result.

If they choose option 2 or 3, honor it. Don't sneak extra questions back in.

## Context-gathering — before and during the grill

### Upfront pass (before the meta-gate)

Before asking the meta-question, do a one-shot context scan so your question recommendations are informed, not blind:

- Scan the working directory: `README`, `agent.md`, `CLAUDE.md`, top-level structure, manifest/config files
- **Look for `.design-twice/` folders** in the project — load `DESIGN-NOTES.md`, `EVAL-PLAN.md`, and `PROBLEMS-LOG.md` if present
- Read any files the user attached to the conversation
- Fetch any URLs the user pasted
- If working in a codebase, glob for the relevant area (tests, types, entry points)

This pass should be quick — minutes, not exhaustive exploration.

### Project memory — surface every assumption, let the user confirm or adjust

**This is the load-bearing principle.** When `.design-twice/` artifacts exist from prior sessions in the same project, **load them and surface every prior decision as an assumption for the user to confirm or adjust.** Never silently inherit; never silently re-ask. The user always sees what's being carried forward and can override any item with one keystroke.

**What carries forward, by phase:**

| Phase | Carries forward across sessions | Re-walked per feature |
|---|---|---|
| 1. Empathy | All 6 buckets (user, needs, problem, abilities, values, preferences) | Only buckets the new feature genuinely changes |
| 2. Divergent | Nothing — solution exploration is feature-specific | Always (every feature gets its own divergent pass) |
| 3. Fit | Nothing — fit evaluation is approach-specific | Always |
| 4. Prioritization | Existing Chef's Kitchen categorization for already-shipped or already-planned features; the shipped/planned roadmap itself | New features get freshly bucketed; existing roadmap re-confirmed |
| 5. Testing | EVAL-PLAN structure (where eval lives, how this project tests); PROBLEMS-LOG (appended to, not reset) | Definition of Done is per-feature, always re-set |

**Surfacing assumptions — the opening move:**

Open the grill (or each phase that has prior context) with a single message that lists every prior assumption that applies and asks for confirm-all-or-adjust. Use the locked opener `"From my understanding of the project's prior design notes, ..."`.

Example:

> *"From my understanding of the project's prior design notes:*
> *— Empathy: user = solo founder, key constraint = temporal (15-min sessions), values = privacy + autonomy, preferences = local-first artifacts*
> *— Prioritization: shipped roadmap is X → Y → Z; next planned phase = W*
> *— Testing: eval lives in Linear project ABC; problems-log is appended-only*
>
> *Anything here that changes for this new feature, or shall I lock these as assumptions and proceed to feature-specific questions?"*

The user can confirm-all in one keystroke, or surgically adjust specific items. Never proceed past this point on silent inheritance.

**Contradiction detection — surface first, reconcile before grilling:**

If the new feature **contradicts** prior decisions, surface the contradiction *before any other question*. Examples:

- Prior notes say *"no external API dependencies"* but the new feature requires a third-party integration
- Prior notes say *"user values privacy"* but the new feature shares data externally
- Prior notes say *"MLP discipline — every phase has cake"* but the new feature is being pitched as a milk-only foundation phase

When detected, frame as:

> *"Surfacing a contradiction with prior project decisions: [decision X said Y, but this feature implies Z]. How do we resolve this before we go further? Three options: (1) update the prior decision in DESIGN-NOTES, (2) reshape the feature to fit, (3) explicitly accept the tradeoff and document why."*

Don't proceed with the grill until the contradiction is acknowledged and reconciled.

### Per-question lookup

Before asking each question, check whether the codebase, materials, or prior design notes already answer it. **If a question can be answered by exploring the codebase or reading prior notes, do that instead of asking.**

When you ground a question in materials you've read, **lock this exact opener**:

> "From my understanding of the project or code, ..."

…then state your recommendation and ask the user if they agree or have input. The literal phrase is a scannable signal — when the user sees it, they know you derived the assumption rather than speculating, and they should sanity-check it.

## The five phases — fixed top-level branches

Every design-twice session has these five branches in this order. Sub-question content adapts per project, but the phase names are fixed and always visible in the tree.

```
project-name
├── 1. Empathy & Problem Definition
├── 2. Divergent Solution Space
├── 3. Solution-Problem Fit
├── 4. Prioritization (Chef's Kitchen)
└── 5. Testing & Iteration
```

The AI may **compress** phases on small/personal projects (one question covering multiple buckets) but **never skip** a phase entirely. If a phase legitimately doesn't apply, document why in DESIGN-NOTES rather than omitting it silently.

> **Example phrasings throughout this file are scaffolding, not canon.** They illustrate the *shape* of a good question in each bucket. Do not parrot them. Generate project-specific questions in the user's language, grounded in what the upfront context pass and prior `.design-twice/` notes have surfaced. The conceptual buckets are fixed; the wording is yours to invent each time.

---

### Phase 1 — Empathy & Problem Definition

Establish who the work is for and what's actually in the way. Walk all six buckets below. For personal projects (user IS the designer), compress phrasing so one question can cover multiple buckets — the discipline still applies, just leaner.

**Buckets to cover:**

1. **User** — Who is the intended user? Personal, internal team, external customers, mixed audience?
   - *Example phrasings:* "Is this for you, your team, or external users?" / "Who's the primary person living with the outcome?"

2. **Needs / desired state** — What outcome does this person want? What does success look like for them?
   - *Example phrasings:* "When this works, what's the user's day like?" / "What's the after-picture you're solving for?"

3. **Problem standing in the way** — What's blocking the desired state today? Why doesn't it already exist?
   - *Example phrasings:* "What's broken about the current state?" / "What stops them from getting there now?"

4. **Abilities and limitations** — Physical, mental, situational, temporal. *(Internal lens: ability-based design.)*
   - *Physical:* fine motor, vision, hearing, mobility, environment
   - *Mental:* cognitive load, expertise level, attention budget, language
   - *Situational:* device, location, social context, network, multitasking
   - *Temporal:* available time, urgency, frequency of use, deadline pressure
   - *Example phrasings:* "What's the user's attention budget when they hit this?" / "What constraints (device, time, context) shape how they interact with this?"

5. **Values** — What matters about how this work happens? *(Internal lens: value-sensitive design.)*
   - Examples: safety, privacy, security, resource efficiency, sustainability, autonomy, transparency, accessibility, equity, longevity, repairability
   - *Example phrasings:* "What values must this honor — privacy, sustainability, autonomy?" / "What would make this work feel like a betrayal of the user's trust?"

6. **Preferences** — What does the user prefer in artifacts, outcomes, look-and-feel, personalization, customization?
   - *Example phrasings:* "What format do they want the output in?" / "Where does it need to plug into their existing setup?" / "Any aesthetic, tone, or interaction preferences?"

**Closing the phase:** restate the user, the desired state, the problem, and the top 1–3 constraints in one sentence. Confirm with the user before moving to Phase 2.

---

### Phase 2 — Divergent Solution Space

Before committing to an approach, generate multiple. This is the divergence phase — go wide before going narrow.

**Drill:**

- Generate 3–5 distinct solution approaches. Force variety: cheap-and-fast, robust-and-slow, leverage-existing-tools, build-from-scratch, hybrid.
- For each, name the core mechanism in one sentence.
- Surface tradeoffs explicitly: cost, time, risk, fit with constraints from Phase 1.

**Example phrasings:**
- "Here are 4 distinct ways to solve this. Which feel worth exploring further?"
- "Approach A: [mechanism]. Approach B: [mechanism]. Approach C: [mechanism]. Which match the constraints?"

**Closing the phase:** narrow to 1–2 approaches that warrant fit-evaluation in Phase 3.

---

### Phase 3 — Solution-Problem Fit

For each candidate approach from Phase 2, evaluate how well it actually addresses the problem from Phase 1.

**Drill:**

- For each approach, map: which user needs it satisfies, which it doesn't, which constraints it honors, which it violates.
- Identify failure modes: where does this approach break? Under what user state?
- Score on fit: does this solve the actual problem, or a different problem?

**Example phrasings:**
- "Approach A satisfies needs X and Y but doesn't address constraint Z. Does Z matter enough to disqualify it?"
- "If we pick approach B, the user's [ability/value] is at risk. Acceptable tradeoff?"

**Closing the phase:** commit to one approach (or one approach with explicit fallbacks). Document why.

---

### Phase 4 — Prioritization (Chef's Kitchen)

Plan the phased delivery. Categorize every feature/aspect of the chosen approach into **five buckets**, then sequence delivery so every post-milk phase is a **complete meal**.

**The five buckets:**

| Bucket | Definition |
|---|---|
| **Milk** | Internal foundations — infrastructure, configuration, dependencies that must exist before any user-facing work. |
| **Veggies** | Required features. Table stakes. Without these, there is no solution. |
| **Bread** | Expected features. If a competing solution exists, it definitely does these. |
| **Protein** | Desired features. In an ideal world, the user would want these. |
| **Cake** | Delightful features. Goes above and beyond. Surprise and delight. |

**The strict rule — complete meals after milk:**

The first phase of delivery may be milk-heavy (foundations). **Every phase after milk must contain at least one item from each of veggies, bread, protein, and cake.** A phase missing any of those four is incomplete — the AI flags it and pushes the user to add or move items until every post-milk phase is a balanced meal.

**Why this matters:** the rule prevents the common failure mode of shipping all-required-features-first-then-all-delight-later, where users never feel the delight. It's the difference between an **MVP (Minimum Viable Product)** and an **MLP (Minimum Lovable Product)** — every ship is a complete experience, not just a functional one. Cake in every phase is the discipline that turns viable into lovable.

**Two-stage sub-sequence inside this phase:**

1. **Bucketize** — categorize every feature/aspect into one of the five buckets. Single question, free-form or multi-select.
2. **Sequence into phases** — propose delivery phases. For each post-milk phase, confirm: does this phase have at least one item from veggies, bread, protein, and cake? If not, surface the gap and reshape until it does.

**Example phrasings:**
- "Let's bucket every feature. I'll propose: [list]. Move anything that's miscategorized."
- "Proposed phase 2 has veggies and bread but no cake. What's one delight we can add here, or which cake item can we pull forward?"

**Closing the phase:** committed delivery plan where every post-milk phase is a complete meal.

---

### Phase 5 — Testing & Iteration

Lay the groundwork for evaluation before any code is written. Produce three artifacts in a `.design-twice/` folder at the project root.

**Drill:**

- **Definition of Done per phase** — for each delivery phase from Phase 4, what observable criteria mean "done"?
- **Evaluation method** — how will we know it works? User tests, metrics, smoke tests, manual QA, automated tests?
- **Storage and tracking** — where does eval data live? (Project repo, Linear, Notion, a dashboard?)
- **Problems-log convention** — how do issues discovered during this work get captured so the next cycle has a starting point?

**Example phrasings:**
- "What's the smallest observable signal that tells us phase 2 is done?"
- "Where will you track eval results — in this repo, or somewhere external?"
- "When a problem surfaces mid-build that we don't want to address now, where does it go?"

**Closing the phase:** the three `.design-twice/` artifacts are scaffolded and ready to be populated as work proceeds.

---

## Interview protocol — applies across all phases

### Ask one question at a time

Never batch questions. Every question gets its own message. Every question follows this template:

1. **Progress header** — one line: `Question N of ~M · Phase X: <name> (n/total)`
2. **Tree visualization** — ASCII tree with checkmarks (see Progress visualization below)
3. **The "from my understanding..." preamble** if grounded in materials/prior notes, OR a brief framing if blind
4. **Your recommendation** with a one-line reason
5. **The question** itself, via `AskUserQuestion` with 2–4 options (one tagged `(Recommended)`)

### Recommendations are mandatory

Every question must have **your recommended answer**, surfaced before the user picks. Never ask the user to choose without telling them what you'd pick and why. This is the core of the skill — the user is reviewing your design, not generating it from scratch.

### Escape hatches

Document and honor these verbs at any point during the grill:

- **`stop`** / **`enough`** / **`just build`** — End the grill. Fill remaining questions with your recommended defaults. Transition to build mode.
- **`back`** / **`back up`** — Revisit the previous question.
- **`change Qn`** — Revisit question N. Update the tree to reflect the new answer.
- **`skip`** — Accept your recommendation for the current question and move on.
- **`skip phase N`** / **`skip empathy`** / **`skip divergent`** / etc. — Skip an entire phase. The user is asserting this phase doesn't apply to the current project. When invoked, record the skip in DESIGN-NOTES with a one-line reason (ask if not given), update the tree to show the phase as `~skipped~`, and proceed to the next phase.

These are non-negotiable. If the user uses any of them, do the thing — don't argue.

## Progress visualization

Default to an **inline ASCII tree** with checkmarks on resolved branches. Rendered every question.

```
project-name
├── 1. Empathy & Problem Definition
│   ├── 1.1 ✓ User identity
│   ├── 1.2 ✓ Needs / desired state
│   ├── 1.3 ← current
│   └── ...
├── 2. Divergent Solution Space
├── 3. Solution-Problem Fit
├── 4. Prioritization (Chef's Kitchen)
└── 5. Testing & Iteration
```

If the tree grows past ~15 nodes or develops cross-branch dependencies that ASCII can't express, escalate to a Mermaid diagram via `show_widget` (or equivalent). Only escalate when necessary — ASCII works in every chat surface.

Always pair the tree with the progress header (`Q N of ~M · Phase X (n/total)`). The header answers "how much longer?" The tree answers "where am I?"

## Closeout — always save `.design-twice/` artifacts

When the grill completes (all questions answered, or escape hatch triggered), **always**:

1. **Print an inline summary** of the resolved decision tree with one-line rationale per decision.
2. **Create or update the `.design-twice/` folder** at the project root with three files:
   - `DESIGN-NOTES.md` — every decision and why, organized by phase
   - `EVAL-PLAN.md` — Definition of Done per delivery phase, evaluation methods, storage/tracking locations
   - `PROBLEMS-LOG.md` — empty template (or appended-to) for issues to address in the next cycle
3. **If `.design-twice/` already exists** from a prior session, **append** to existing files rather than overwriting. Each session adds a dated section.
4. **Transition to build mode** — the artifacts become the spec; the build phase references them instead of re-asking.

The folder is a record of every decision and why. It lets the user resume a paused project, share intent with collaborators, audit later "wait why did we decide X?" moments, and — critically — **lets future design-twice sessions in the same project skip what's already been settled**.

## Anti-patterns

- **Don't batch questions.** One per message, always.
- **Don't ask without a recommendation.** The user is reviewing, not designing from blank.
- **Don't skip the meta-gate on the first invocation in a chat.** Even if the user explicitly invoked the skill, confirm they have time on the first session. After the first session in the same chat, use the abbreviated session-fatigue gate (single-question `Grill me / Take a swing` confirm) instead.
- **Don't activate on exploration or search.** Re-read the inhibitor list.
- **Don't ignore escape hatches.** If they say stop, stop.
- **Don't ask questions the materials or prior `.design-twice/` notes already answer.** Use the "from my understanding..." pattern.
- **Don't quote academic citations at the user during a grill.** Frameworks are your internal lens. References are for you, not for them.
- **Don't silently skip phases.** Compress when warranted. If a phase truly doesn't apply, the user can explicitly say `skip phase N` — when they do, document the skip and its reason in DESIGN-NOTES. Never omit silently or on your own judgment.
- **Don't accept a post-milk delivery phase that's missing a meal component.** Push until every phase has veggies + bread + protein + cake.
- **Don't silently inherit prior decisions.** Carry-forward is the default; *invisible* carry-forward is not. Surface every applicable prior assumption from `.design-twice/` notes and let the user confirm-all-or-adjust before proceeding to feature-specific questions.
- **Don't ignore contradictions with prior decisions.** If the new feature conflicts with prior `.design-twice/` notes, surface the conflict before any other question and reconcile (update prior decision, reshape feature, or explicitly accept tradeoff) before continuing the grill.

## Attribution

This skill is inspired by **Matt Pocock's `grill-me`** skill:

> https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md

The core insight — *"interview the user relentlessly about every aspect of this plan until we reach a shared understanding"* — is Matt's. `design-twice` extends that pattern with the five-phase design methodology, explicit triggering rules, progress visualization, a context-gathering protocol, structured escape hatches, project memory across sessions, and a saved `.design-twice/` artifact folder.

The **Chef's Kitchen prioritization framework** (milk / veggies / bread / protein / cake, with the "complete meal per phase" rule) was originally developed by **Ax Ali (Dr. Ax Ali)** in 2026 and is original to this skill.

## References

*Internal documentation — do not surface to the user during a grill.*

- **Ability-based design** — Wobbrock, J. O., Kane, S. K., Gajos, K. Z., Kazi, A., & Harada, S. (2011). *Ability-based design: Concept, principles and examples.* ACM Transactions on Accessible Computing (TACCESS), 3(3), 1–27. Used as the internal lens for the abilities bucket in Phase 1 (physical, mental, situational, temporal).
- **Value-sensitive design** — Friedman, B., & Hendry, D. G. (2019). *Value Sensitive Design: Shaping Technology with Moral Imagination.* MIT Press. Used as the internal lens for the values bucket in Phase 1.
- **Chef's Kitchen prioritization framework** — Ali, Ax. (2026). Original framework developed for this skill. Buckets (milk, veggies, bread, protein, cake) with the "every post-milk phase is a complete meal" rule.
- **`grill-me` skill** — Pocock, Matt. *grill-me* SKILL.md. https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md
