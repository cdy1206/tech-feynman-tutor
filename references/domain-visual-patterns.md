# Domain Mental Models, Element Timing & Visual Blueprints

Use this reference to decide **when** to bring in diagrams, tables, lists, formulas, and code—and **what kind of diagram** hits the domain's real bottleneck.

---

## 1. Element Timing & Format Rules (When to Use What)

Human brains absorb hard engineering fastest in one direction:
> **Concrete Problem / Failure → Visual Spatial Model → Precision (Code or Estimation Formula) → Tabular Compression**

| Element | Best Moment to Introduce | When NOT to Force It |
| :--- | :--- | :--- |
| **Diagram (PNG)** | Right before prose/code whenever there is **branching, state transitions, multi-actor handoffs, before/after resource contrast, or tensor/data shape mutation**. Max **1–2 irreplaceable PNGs per lecture**. | **Never draw**: pure unlinked lists, linear 2–3 step flows without branches, or self-evident 10-line code (use syntax highlighting instead). |
| **Code / Prompts / Commands** | **Always lead with 2–4 plain sentences** (purpose, concrete failure motive, prerequisites, and new term definitions such as `联调`) before any `<pre>` block or step list. **Three high-signal modes**: (1) *Macro Tour* upfront (15–25 line skeleton showing file structure only); (2) *Dummy-First Native* (10–20 line raw minimal implementation + honest simplification disclaimer before bringing in `Celery` / `LangGraph` / `ORM`); (3) *Mechanism Zoom-In* after diagram/intuition, stripped to 10–25 core lines with causal comments (or 2–3 step **Escalating Error Logs** showing failure cascade). | **Never place a naked code block, prompt, or CLI list directly beneath a heading** with zero framing prose, and do not dump 60+ lines of boilerplate imports/configs into the narrative flow. |
| **Formula** | **Engineering Estimation First**: Do not force abstract proofs into CRUD/API lessons. For Infra/LLMs, introduce **back-of-the-envelope formulas** (memory, latency, token cost) right after clarifying the 2–3 driving factors, and **plug in concrete numbers step-by-step**. | Never drop a formula first and translate symbols afterward; never force math onto pure workflow routing. |
| **Table** | **Lead with 2–4 framing sentences first**: explain *why the table exists, how items are categorized/grouped, how to read columns, when to choose which option, and key caveats*. Great for multi-dimensional tradeoffs (`>= 2` items × `>= 2` attributes), status/error matrices, and self-contained chapter-end handbooks. | **Never place a naked table right under a heading, diagram, or code block** with zero introduction. Never build **shallow "directory-pointer" tables** (`Term \| 1-phrase slogan \| See Lecture X`) in middle chapters—put full syntheses at chapter end with complete definitions and mechanisms. Also skip huge terminology dumps in Lecture 1 before readers see what they do. |
| **Numbered List (`1. 2. 3.`)** | Strict causal order, execution sequence, diagram walkthrough steps, or fixed-count failure enumerations. | Do not use for unordered parallel ideas. |
| **Bullet List (`-`)** | Unordered parallel short items (1–2 sentences each). | If each bullet starts repeating sub-labels (`Pros: ... / Cons: ... / Use when: ...`), convert it into a **Table**. |

---

## 2. Domain Mental Anchors (LLMs, Backend, Agents & ML Infra)

### 大模型 (LLMs)
- **Everything is Tensor Shapes**: Track `[B, T, D]` or `[B, H, T, d_head]`—shape changes reveal bugs faster than prose.
- **Two Regimes**: Prefill is **compute-bound**; Decode is **memory-bandwidth-bound** (loading weights + KV cache per token).
- **Prefix Cache Sensitivity**: Unstable mid-prompt fields or dropped reasoning segments break prefix caching and multiply token cost.

### 后端系统 (Backend & Distributed Systems)
- **Invariants Under Concurrency & Failure**: Ask *"What breaks if two identical requests hit at the exact same millisecond, or the worker crashes mid-write?"*
- **Read vs. Write Amplification & Outbox Boundaries**: State transitions + event logs belong in the same DB transaction; network/queue hops sit outside or use Outbox.
- **Idempotency & Tenant Isolation**: Keys must bind `(org_id, action, object, version)`; tenant scope belongs inside SQL `WHERE` clauses, not caller memory.

### AI Agent 架构 (Agent Engineering)
- **Workflows vs. Agents**: Prefer deterministic code paths with LLM calls at fixed nodes; only let the LLM drive a dynamic loop when open-ended branching is genuinely needed.
- **Harness & Mechanical Invariants**: The scaffolding, budget caps (`max_steps`, `max_tokens`, timeouts), sandboxes, and automated structural checks matter as much as the prompt.
- **Traces as Eval Fuel**: `trace` records are not just for debugging—they feed offline regression datasets and `pass@k` / `pass^k` evaluations.

### 分布式训练与 AI Infra (Distributed RL / Training)
- **Decouple Roles from GPUs**: Compare static co-location vs. time-shared placement (`sleep / wakeup / offload`) and zero-copy parameter resharding (`training layout ↔ rollout layout`).
- **GPU Memory Accounting**: Break every step down into **Weights + Gradients + Optimizer States (Adam) + Activations + KV Cache** and verify against device VRAM (e.g., 80 GB H100).

---

## 3. Diagram Decision Matrix (`6 + 2` High-Value Patterns)

| Content Pattern | Best Diagram Type | Visual Guardrails |
| :--- | :--- | :--- |
| **1. Before / After Timeline Contrast** | **Dual-Lane Comparison** (`Sync vs Async`, `TRL vs verl`, `Padding vs Varlen`) | Same concrete sample or workload on top vs. bottom; highlight exact bottleneck eliminated. |
| **2. Data Gate / Write Fan-Out** | **Concrete Sample Breakdown / Flow Pipeline** (`T-9527` across Schema gates or `1 Run -> 47 rows` fan-out across 8 tables) | Trace **ONE real concrete sample** left-to-right with exact proportions/exits (`53% events`, `422`) + optional daily-scale strip (`10万/天 × 47 = 470万行`); never dump field docs in boxes. |
| **3. Lifecycle & Forbidden Transitions** | **State Diagram with Guardrails** | Dashed groups for active vs. terminal; mark **forbidden jumps** with dashed red `✕` edges (`running ✕→ cancelled`). |
| **4. Multi-Actor Async Handoff** | **Sequence Diagram** | Vertical lifelines + numbered horizontal arrows (`1..N`) whenever `>= 3` actors coordinate asynchronously. |
| **5. System Boundary & Panorama** | **Hero Internal Module Spine + Complete External Loop** | Center hero box shows **internal `N` modules/stages (`1..N`)**; **every external entity gets its own box** and **all direct solid & downstream dashed arrows stay connected and labeled**—never drop external edges into a disconnected grid. |
| **6. Memory / DB Keys** | **Key-Pointer / Minimal ERD** | Show ONLY table/dict name + lookup/PK/FK pointers (`org_id + key -> run_id -> RunRecord`). |
| **7. Selection / Cost-Complexity Tradeoff** | **2×2 Quadrant or Boundary Curve** | Use when teaching *"When to use X vs. simpler Y"* (e.g., Autonomy vs. Determinism, VRAM vs. Recomputation). |
| **8. Static Lists / Pros & Cons** | **NEVER draw a diagram** | Use Markdown tables + concise code blocks directly. |

---

## 4. Five Visual Quality Guardrails (`防堆积五律`)

1. **1–2 Irreplaceable PNGs per Lecture**: Never exceed 12–15 nodes per diagram; merge overlapping before/after & decoupling diagrams into one stronger figure.
2. **Box Text Hard Cap**: Short title + `<= 12`-char tag/phrase (or concise 1-line desc in panorama cards). Move paragraphs to prose/tables.
3. **25–35% Breathing Space**: Generous margins (`>= 24px`) and wide arrow corridors (`>= 75px`) when arrows carry text pills so labels never touch borders.
4. **Restrained Palette**: Pure `#ffffff` background; neutral slate (`#f8fafc` / `#cbd5e1`) for secondary entities; **1 hero blue** (`#2563eb`) for the protagonist and direct handoffs, plus minimal semantic red/green only for error/pass markers.
5. **Engine Selection & Self-Inspect**:
   - **Deterministic Engine (`drawio` / HTML-SVG via Playwright)**: Best when exact code/API/enum spellings, dense `1..N` panorama boxes, or precise multi-actor sequence arrows are required. Use `~/.gemini/config/skills/drawio/scripts/mermaid-to-drawio.js` + `render-drawio-png.py` when `drawio` is installed; otherwise render clean white-background HTML/SVG PNGs via Playwright (`device_scale_factor=2`).
   - **AI Image Generation (`image-generator` in Antigravity / `imagegen` `image_gen` in Codex)**: Great for **spatial mental models, hardware/memory topology intuition** (e.g., GPU VRAM breakdown, Prefill vs. Decode bottleneck, DP/TP/FSDP placement), **clean editorial whiteboard diagrams**, and **conceptual Before/After contrasts** where visual hierarchy matters more than verbatim code strings.
     - *Antigravity*: invoke the `image-generator` subagent with an explicit brief (pure `#ffffff` background, restrained slate + `#2563eb` hero blue palette, `25–35%` whitespace, flat editorial diagram style—no dark neon/3D clutter, short exact labels).
     - *Codex*: use the built-in `imagegen` skill / `image_gen` tool (CLI fallback `scripts/image_gen.py` only when explicitly requested). When embedding into a project or doc, copy the chosen PNG from `$CODEX_HOME/generated_images/` into the target assets directory rather than referencing `$CODEX_HOME` directly.
   - **Always Self-Inspect Before Embedding**: Inspect every generated PNG (`read_file` in Antigravity; `view_image` in Codex) to confirm zero misspelled/garbled text, zero overlapping arrows, zero clipped labels, and crisp contrast. If an AI-generated diagram garbles labels, simplify labels and regenerate once—or fall back immediately to deterministic HTML/SVG / `drawio`.

---

## 5. `generative_ui` Usage Rules

- **Primary Use — Per-Part Interactive Quiz Cards (with Per-Option Misconception Feedback)**: Compact `<= 450px` inline widget (2-card tabs, flush transparent layout, `var(--*)` semantic tokens, instant `✓`/`✕` feedback) at the end of every part in chat; self-contained `<html5-block>` (`html-box-height-mode="auto"`, scrollable `.quiz-shell`) in Feishu Cloud Docs. Follow HF `quiz.mdx` conventions: give **every distractor option** (`[letter, text, opt_explain]`) a 1-sentence inline feedback hint when clicked so learners see *why* that specific wrong answer fails immediately, keeping the full synthesis `.exp-box` for solved/revealed state.
- **Interactive Mechanism Widgets (Selective Only)**: Build parameter sliders/steppers **only** when manipulating parameters reveals dynamic math/state mechanics static PNGs cannot show (e.g., KV cache `t=1..8` memory bar, Causal Attention mask, Sampling `Temp/Top-k/Top-p`, MVCC timeline, Agent ReAct context budget). Never force fake interactive playgrounds onto CRUD/API tutorials.
