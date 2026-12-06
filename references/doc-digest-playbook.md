# Document Re-teaching & Reorganization Playbook (Mode B)

Use this playbook when the user provides existing handouts, course chapters, code walkthroughs, or bloated notes and asks you to reorganize and explain them clearly while preserving full engineering substance.

---

## Step 0: Diagnose Source Quality & Route to the Right Spine

Before splitting or rewriting, inspect the source outline and decide **which structural spine** fits best:

1. **Strong Existing Spine? Preserve & Polish ("保骨精讲")**:
   - If the source already follows a clean progressive arc (e.g., `Part A` mental model → `Part B` layer-by-layer → `Part C` physical assembly → `Part D` comparative accounting → `Part E` closing calculation; or `ACT 0~8` code trace), **do NOT tear it down** to force a different template.
   - Keep the strong skeleton and upgrade it by adding two-tier terminology glosses, missing prerequisite bridges, back-of-the-envelope calculations, and per-part quiz cards.
2. **Fragmented / Bloated Source? Route by Archetype**:

| Archetype | When to Pick It | Canonical Output Spine |
| :--- | :--- | :--- |
| **1. System Architecture / Modules** | Multi-endpoint services, layered backends, distributed frameworks | **`1 + N + M`** (Macro Anchor → Relay-Mapped Parts → Assembly, Evolution & Deepened External Handoff) |
| **2. Code Loop / Call-Chain Trace** | Training step walkthroughs (`fit()`), agent runtime loops | **`DataTrace / ACT`** (Pick 1 tracked artifact + `ENTRY→EXIT` map → Step stations adding 1 thing each → Shape microscope → Key fork & traps) |
| **3. Incident / Iteration Casebook** | Production bugs, iteration postmortems, evaluation fixes | **`Detective Loop`** (Anomalous sample → Layer-by-layer isolation → Surgical fix → Before/After check on the same sample) |
| **4. Prerequisite Toolbox / Configs** | Parallel mechanism primers (DP/TP/FSDP), CLI/YAML stacks, Runbooks | **Parallel Tool Cards** (Pain point + before/after visual + estimation math) or **Purpose-Bucketed Reverse Index** |

---

## Spine 1 Deep Dive: `1 + N + M` (For System Architecture Chapters)

### Turn 1 (`1` · Macro Anchor, Minimal Tour & Relay Map)
1. **Opening Preview**: State chapter goal and plainly preview what Lecture 1 covers (plus the `1 + N + M` roadmap).
2. **Concrete Failure Motivation**: Open with a concrete scenario (1–2 sentences) and show why the naive synchronous/monolithic approach fails (Before/After diagram + concise comparison table including *when NOT to over-engineer*).
3. **Foundational Concepts Only (Two-Tier Terminology)**:
   - Unpack **Tier-1 global cornerstones** thoroughly (the few core concepts without which Lecture 1 cannot stand).
   - **Defer exhaustive checklists & specs**: Do **not** dump full 8-item requirement lists, 6-endpoint parameter specs, or full config tables in Lecture 1 before the reader learns the mechanisms. Demonstrate **1 minimal primary flow** (e.g., create + query) and defer detailed specs to the corresponding `N` or `M` lectures.
4. **Macro Skeleton Code Tour (Optional Upfront Preview)**:
   - Show a compact 15–25 line runnable file skeleton + sample payload to give physical file intuition.
   - Only point out what categories of elements exist (1 line each)—**deliberately hold off** on explaining decorators, class validation, or framework internals until later lectures.
5. **Internal Relay Map × Complete External Panorama**:
   - First give a **1–2 sentence plain face-check** for upcoming internal modules, external entities, and key artifacts (`checkpoint`, `trace`).
   - Show **one merged panorama diagram**: center hero box displays the **N internal relay steps** (so Lectures `2..N+1` share one backbone), while external entities (`一实体一框`) retain **all labeled connecting arrows** (vivid solid for direct handoffs, muted dashed loop for downstream).
   - Follow immediately with a **plain-speech numbered walkthrough using inline parenthetical glosses** (e.g., `run_id（相当于取餐凭据单号）`).
6. **Closing & Handoff + Quiz**: Plain recap of what to remember + explicit explanation of **how Lecture 2 connects to Lecture 1** + 5–6 question quiz card.

### Turns 2..N+1 (`N` · Relay-Mapped Part Dissection)
1. **Opening Coordinate + Preview**: Display the relay bar highlighting the current stick, link to what the previous lecture built, and preview what this lecture solves.
2. **Just-in-Time New Terms**: Define any new syntax, status codes, or concepts **before** using them in code or pitfalls.
3. **Natural Unit Grammar (NO Mechanical 6-Step Formula)**: Choose the flow that fits each unit's nature:
   - *Contract / Boundary* → Counter-example breaks → boundary rule → concrete sample pass vs. reject.
   - *Control Flow / State* → Trigger → legal vs. forbidden paths (diagram) → concurrency/side-effect danger.
   - *Selection / Tradeoff* → Conflict scenario → multi-dimensional table → when to pick each option.
   - *Syntax / Carrier* → 1-line translation → 5–15 line snippet → role in the whole.
   - *Performance / Capacity* → Bottleneck → visual → estimation formula with real numbers plugged in.
4. **Closing & Handoff + Quiz**: Recap key takeaways + explain how this piece hands off to the next lecture + 5–6 question quiz card.

### Closing Turns (`M` = 1–3 · Re-Assembly, Architecture Evolution & Verification)
Split `M` into 1–3 comfortable turns depending on density:
- **`M1` · Internal Re-Assembly & Folder Architecture**: Put the `N` dissected parts back together into the layered codebase (`routes → schemas → services → repositories`), tracing one full internal request end-to-end.
- **`M2` · Self-Evolution, Real Concurrency Traps & Anti-Overengineering**: Critique the assembled layer itself—e.g., race conditions under concurrency (TOCTOU before DB unique constraints), centralizing error handling, scaling paths, and **when a simpler design beats this architecture**. Include a quantitative closing exercise if applicable.
- **`M3` · Deepened External Handoff & Full Delivery Verification**: Revisit the external collaboration sequence with full internal mastery (one level deeper than Lecture 1, while respecting chapter boundaries); preserve **all** Given/When/Then tests, AI Coding prompts, verifier scripts, Postman/CLI commands, operational Runbooks, and the final synthesis quiz card.

---

## Spine 2–4 Quick Blueprints

- **Spine 2 (`DataTrace / ACT`)**:
  - `ACT 0`: Choose 1 concrete payload/packet + draw `ENTRY → EXIT` map.
  - `ACT 1..K`: Walk chronologically; each station adds **only 1 new transformation** + skeleton code.
  - Include 1 **Microscope** section tracking exact tensor/data shape changes (`[B, T, D]` or `100 prompts × n=5`), 1 **Core Branch Diff** (e.g., PPO vs. GRPO differs in 1 place), and common pitfalls.
- **Spine 3 (`Detective Loop`)**:
  - Per case: `Symptom (exact failing input/output) → Root-Cause Isolation (why it's data/contract/retrieval, not just prompt) → Surgical Fix → Before/After Verification on the same failing sample`.
- **Spine 4 (`Toolbox / Reverse Index`)**:
  - *Concept Toolbox*: Independent parallel units (`1 pain point + 1 before/after visual + 1 estimation formula`).
  - *Config / Mod Map / Runbook*: Group fields by **engineering purpose hierarchy**, provide a **bidirectional lookup table** (`Goal → File/Line/Flag`), and keep concrete copy-paste recipes.

---

## 5-Pass Noise Filtering & Quiz Rules

1. **Extract Spine**: Map every source section to `[Title] → 1 question it answers → core takeaway`. Surface buried conclusions to the top and flag missing prerequisites (`[前置补全]`) right before they are needed.
2. **Noise Triage & Anti-Exaggeration**:
   - Delete AI clichés (`在当今大模型时代…`), repetitive summaries, and 300-word bloated stories.
   - **Never use third-person commentary** (`原文提到… / 作者写了…`).
   - **Never invent exaggerated slang, puns, or scary nicknames** (e.g., no `"雪崩坑"`, `"神兽"`, `"炸裂"`). Use real engineering terms paired with calm, vivid parenthetical glosses.
   - Ban corporate buzzwords (`抓手`, `底座`, `赋能`, `颗粒度`, `闭环`, `拉通`, `本身`).
3. **Micro-Traces Over Bloated Metaphors**: Replace long restaurant/library stories with a 3-item concrete technical trace or a `<= 15`-word analogy.
4. **Notation / Estimation Bridge**: Whenever formulas or dense metrics appear, introduce a compact symbol/estimation table and **plug in concrete real numbers** (e.g., 70B BF16 memory breakdown).
5. **Per-Part Quizzes (`5–6` Single-Choice Questions)**:
   - Place solvable source questions **verbatim** at the exact lecture where that concept is mastered.
   - Add interviewer-style scenario/failure questions to reach **5–6 total** per lecture (strictly zero spoilers for later lectures).
   - **In Chat**: Embed via `generative_ui` (`write_file` + `<agent-embed>`, 2-card tabs, `<= 450px` tall).
   - **In Feishu Cloud Docs**: Export as self-contained `<html5-block path="@./...html"/>` per `lark-doc-xml-extended-blocks.md` (`html-box-height-mode="auto"` + fixed-height scrollable `.quiz-shell` container so expanding answers never clip; inline CSS/JS with zero external CDN dependencies).
