# Domain Mental Models & `generative_ui` Visual Blueprints

Use this reference in **Step 2 (Intuition)**, **Step 3 (`generative_ui`)**, and **Step 4 (Code/Math)** so explanations hit the actual bottleneck of each domain instead of generic diagrams.

---

## 1. 大模型 (LLMs)

### Key Mental Anchors
- **Everything is Tensor Shapes**: Track `[B, T, D]` (Batch, Sequence Length, Hidden Dim) or `[B, H, T, d_head]` at every step—shape mismatches expose conceptual confusion faster than prose.
- **Two Distinct Regimes**: Prefill is **compute-bound** (parallel matrix-multiply over all prompt tokens); Decode is **memory-bandwidth-bound** (loading full model weights + KV cache to emit 1 token).
- **Residual Stream as Shared Bus**: Attention reads/routes across positions; MLP reads/writes knowledge per position; residual `+` keeps gradients and representations intact.

### High-Value `generative_ui` Interactive Widgets
| Topic | Recommended Interactive Control | What Must Change Visually |
| :--- | :--- | :--- |
| **KV Cache / Prefill vs Decode** | `Step` token counter (`t = 1..8`) + Toggle (`朴素重算` vs `KV Cache`) | Highlight cached `K,V` rows vs newly computed vector; live bar comparing total FLOPs vs KV memory bytes |
| **Self-Attention & Causal Mask** | Clickable query token (`i`) + Toggle (`双向Encoder` vs `Causal Mask`) | Highlight row `i` weights, mask future cells `j > i`, show weighted sum forming output vector |
| **RoPE (旋转位置编码)** | Relative distance slider (`Δpos`) + frequency dim selector | 2D vector rotation showing dot product depends only on `Δpos` |
| **LoRA 微调** | Rank `r` slider (`2, 4, 8, 64`) | Split `W_0 (d×d)` frozen block + `A·B (d×r × r×d)` trainable parameter count & VRAM delta |
| **Sampling (Temp / Top-k / Top-p)** | Sliders for `Temperature`, `Top-k`, `Top-p` | Live normalized probability bar chart over 6 concrete candidate tokens |

---

## 2. 后端系统 (Backend & Distributed Systems)

### Key Mental Anchors
- **Invariants Under Concurrency & Failure**: Ask "what holds true when two requests interleave or one node crashes mid-write?"
- **Read vs Write Amplification**: Every index, WAL log, cache layer, or LSM compaction trades write cost against read latency or memory.
- **Time & Network Are Unreliable**: Clocks skew, packets reorder/duplicate, and retries require idempotency keys or fencing tokens.

### High-Value `generative_ui` Interactive Widgets
| Topic | Recommended Interactive Control | What Must Change Visually |
| :--- | :--- | :--- |
| **事务隔离级别 / MVCC** | Timeline scrubber (`Step 1..6`) + Isolation dropdown (`RC / RR / Serializable`) | Two parallel tracks (`Tx A`, `Tx B`), ReadView active-tx list, and highlight when Dirty/Non-Repeatable/Phantom read occurs |
| **Cache-Aside 读写一致性** | Order toggle (`先删缓存再写DB` vs `先写DB再删缓存` vs `延迟双删`) + Step button | Request A & B timeline showing exact interleaving step where stale data enters Redis |
| **限流算法** | Burst traffic button (`+5 req`) + Algorithm switch (`固定窗口 / 滑动窗口 / 令牌桶`) | Live bucket/window counter showing boundary spike pass vs smooth throttling |
| **Raft 共识 / 主从复制** | Action buttons (`Append Log`, `Kill Leader`, `Partition`) | Node states (`Follower/Candidate/Leader`), `term`, `commitIndex`, and quorum majority indicator |
| **B+Tree vs LSM-Tree** | Workload toggle (`点查读多` vs `高频顺序/随机写`) | Disk I/O path trace comparing in-place page split vs MemTable → WAL → SSTable compaction |

---

## 3. AI Agent 架构 (Agent Engineering)

### Key Mental Anchors
- **Workflows vs Agents (Anthropic Framing)**: Workflows execute **deterministic code paths** calling LLMs at fixed nodes; Agents let the **LLM dynamically control the loop and tool selection**—default to Workflows unless dynamic branching is genuinely needed.
- **Context Window = Finite RAM**: System prompt + tool JSON schemas + conversation history + tool outputs all compete for the same token budget; bloated tool outputs silently degrade reasoning.
- **Stateless Harness + Append-Only Log**: The message/event array *is* the runtime state; inspectability, replay, and human-in-the-loop checkpoints come from keeping control flow explicit rather than buried in framework classes.

### High-Value `generative_ui` Interactive Widgets
| Topic | Recommended Interactive Control | What Must Change Visually |
| :--- | :--- | :--- |
| **Agent Loop (ReAct / Tool Calling)** | `Next Turn` stepper (`Turn 1..4`) + Toggle (`成功闭环` vs `工具报错重试`) | Show exact `messages[]` array growing + LLM decision (`tool_call` vs `final_answer`) + Context token meter |
| **Workflow vs Dynamic Agent Patterns** | Pattern selector (`Prompt Chain / Router / Parallel / Orchestrator-Worker / Evaluator-Optimizer`) | Topology diagram + live badges for Latency, Token Cost, Determinism, and Debuggability |
| **Context Engineering / 记忆压缩** | Turn counter slider + Toggle (`全量历史` vs `摘要压缩 + 外挂检索`) | Stacked token-budget bar showing System / Tools / Raw Outputs / Summary and where truncation/attention-dilution hits |
| **Multi-Agent Handoff & Guardrails** | Scenario toggle (`单 Agent` vs `Coordinator + Subagent`) + Failure injection (`工具死循环 / 幻觉参数`) | Message bus trace + circuit-breaker / max-iterations guard triggering safe fallback |

---

## Diagram Decision Matrix: When to Draw, Which Type, and Anti-Clutter Guardrails

Synthesized from **Anthropic / Claude Code**, **OpenAI Open Design**, **Google Cloud / Simon Brown C4**, **ByteByteGo**, **Jay Alammar / Distill.pub**, **Kimi / Qoder**, and **Zhihu top engineering guides**:

### 1. What MUST Be Drawn vs. NEVER Drawn (6+1 Rule)

| Teaching Content Pattern | Diagram Type to Use | Visual Focus Rule |
| :--- | :--- | :--- |
| **Lifecycle & Transitions** (e.g., `RunStatus` 6 states, order states) | **Minimalist State Diagram** (`stateDiagram-v2` / compact nodes) | Dashed groups for active vs terminal; node = `code_name` + `2–4 char CN label` ONLY; arrows = short trigger verbs |
| **Data Validation / Filtering / Serialization** (e.g., `CreateRunRequest` → `RunResponse`, Tensor shape transform) | **Concrete Data-Flow Pipeline** (Jay Alammar / Anthropic Gate style) | Trace **ONE real concrete sample** (`ticket T-9527` JSON) left-to-right across gates (`Validate -> Strip org_id -> ISO time`); show exact side exit (`422`) — NEVER dump all class attribute docs in boxes |
| **Execution / Decision Flow** (e.g., `FastAPI` 5-stage routing, `idempotency_key` 3 branches, `def` ThreadPool vs `async` EventLoop) | **Directed Flowchart** (`flowchart LR/TD`) | Strict single reading direction; explicit conditional diamond/gate; concise edge outcome (`201 / 200 / 409`) |
| **Multi-Actor Temporal Handoff** (e.g., `Client -> API -> Queue -> Worker -> DB -> SSE`) | **Sequence Diagram** (`sequenceDiagram` via `mermaid-to-drawio.js`) | Vertical lifelines + numbered horizontal arrows (`1..N`); zero internal implementation paragraphs inside actor boxes |
| **System Layering / Context Boundary** (e.g., 4-layer code folders, `Run API` external neighborhood) | **C4 Context / Layered Container Diagram** | **Never mix C4 levels** (don't mix URL routes with DB columns); use **1 hero accent hue + muted neutral gray neighbors**; use spatial containment instead of arrow spaghetti |
| **Memory Dictionaries / DB Foreign Keys** (e.g., `runs` / `events` / `idempotency_index`) | **Key-Pointer / Minimal ERD** | Show ONLY dict/table name + lookup/primary/foreign keys (`org_id + key -> run_id -> RunRecord`); omit prose descriptions |
| **Static Field Lists / Pros & Cons / Feature Matrices** | **NEVER draw a diagram** | Use **Markdown tables + concise code blocks** directly; box-wall diagrams of bullet lists are cognitive noise |

### 2. Five Anti-Clutter Visual Guardrails (`防堆积五律`)

1. **One Diagram, One Job (宁增小图，绝不堆大图)**: A single diagram should never exceed **12–15 primary nodes** and must answer **only one question**. If a turn teaches 2–3 distinct dynamic mechanisms (e.g., data filtering + state flow, or event-loop contrast + routing pipeline), draw **2–3 small crisp diagrams** instead of cramming everything onto one giant 3-column canvas.
2. **Box Text Hard Cap (`框内极简字数`)**: Every box holds **at most 1–2 short lines** (short title + ≤12-character tag). If you catch yourself writing 3+ bullet points or full sentences inside a shape, STOP and move that explanation into prose/tables.
3. **25–35% Breathing Space (`留白大于连线`)**: Generous outer margins (≥20px) and 36–50px gaps between shapes; prefer Mermaid → drawio auto-layout (`mermaid-to-drawio.js`) for standard `stateDiagram-v2`, `sequenceDiagram`, and `flowchart` so spacing stays clean automatically.
4. **Restrained Palette (`极简克制配色`)**: White background; neutral slate/gray (`#f8fafc` / `#cbd5e1`) for surrounding structure; **1 primary focal color** (`#2563eb` blue) for protagonist/main flow + minimal semantic dots (green success / red reject / amber wait) ONLY where state semantics require them.
5. **Position > Arrows (`层级大于箭头`)**: Use outer dashed grouping boxes for containment/layers instead of drawing redundant arrows everywhere.

## Tool Split: `drawio` (High-Res PNG Diagrams) vs. `generative_ui`

- **Use `drawio` (`~/.gemini/config/skills/drawio/SKILL.md`) for ALL static diagrams** (architecture maps, flowcharts, sequence diagrams, state machines `stateDiagram-v2`, ER diagrams):
  - **Visual Hierarchy Rule (Focal Highlight + Muted Background)**: Never color every component in equally bright rainbow hues when a chapter focuses on ONE protagonist (`e.g., Run API`). **Enlarge and vividly highlight the protagonist entity and its direct incoming/outgoing arrows**, while keeping unrelated downstream entities (`Worker`, `Runtime`, `Tool`, `SSE`, etc.) and their internal links in **pale neutral grays** so the learner's attention locks onto the chapter's subject immediately.
  - **Why**: Native chat Mermaid renders dark, cramped horizontal strips in dark-mode UI. Converting diagrams via `drawio` produces crisp, bright white-background PNGs plus editable `.drawio` files.
  - **How**:
    1. For standard flowcharts, sequences, or state machines, write clean Mermaid syntax per `~/.gemini/config/skills/mermaid-diagrams/SKILL.md` and convert via `~/.gemini/config/skills/drawio/scripts/mermaid-to-drawio.js` (or hand-author `mxGraphModel` XML per `~/.gemini/config/skills/drawio/references/xml-essentials.md` when fixed multi-column/swimlane/table cards or exact orthogonal cross-zone routing are needed).
    2. Inspect/crop/export crisp PNG via `~/.gemini/config/skills/drawio/scripts/render-drawio-png.py <in.drawio> <out.png>`, verify the output PNG with `read_file` for zero overlapping labels, then embed the PNG + link `.drawio` + `app.diagrams.net` edit URL.
  - Only show raw ```mermaid``` code blocks in chat if the user explicitly asks for Mermaid text.
- **Use `generative_ui` Selectively & Purposefully**:
  1. **Always for Per-Part Quiz Cards**: Compact `<= 450px` clickable `A/B/C/D` single-choice cards at the end of every part/turn (**5–6 questions total per part** in 2-card tabs, preserving solvable source questions verbatim + 4–5 tech-company interviewer-style supplement questions).
  2. **Do NOT Force Pointless Playgrounds**: Never fabricate button-clicking CRUD/API playgrounds where static diagrams + clear code already tell the whole story cleanly—they distract and confuse learners.
  3. **Use Interactive Mechanism Widgets ONLY When Parameter Manipulation Reveals Hidden Math/State Dynamics**:
     - Algorithmic sliders / continuous tuning (e.g., Sampling `Temp / Top-k / Top-p`, Causal Attention mask weights, KV Cache `t = 1..8` memory bar, Raft leader kill/partition timeline).

## Minimal Widget Design Checklist (Paired with `generative_ui`)

- **Fit Inline**: Keep total height compact (`<= 450px`) so the user interacts right inside the chat without internal scrolling.
- **Strict Low-Text Visual Rule**: Inside diagram boxes, show ONLY a short component name + chapter/status pill (e.g., `FastAPI · ch1`, `status: queued`, `HTTP 201`). **Never put bulleted sentences or mini-paragraphs inside diagram cards.** Keep at most 1 concise caption line at the bottom.
- **Visual Encoding First**: Use SVG arrows, step-highlighting, color-coded pass/fail chips, and clickable buttons rather than text grids.
- **Show Cause & Effect**: Every control (`button`, `input`, `range`, `select`) must visibly highlight nodes, trace intermediate stages, or change state immediately.
