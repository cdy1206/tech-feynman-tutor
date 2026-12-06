# Document De-bloating & Re-teaching Playbook (Mode B)

Use this playbook when the user provides a teacher's handout, blog post, transcript, or AI-padded notes that feel **obscure**, **AI-heavy**, or **bogged down by bloated examples**, and asks you to explain it clearly *along the author's line of thought*.

## Core Rule: Mentor Voice, Better Structure, Full Substance

- **First-Person Mentor Voice (Natural Flow, Zero Robotics)**: Teach directly as a senior engineer walking the learner through the system at a whiteboard. **NEVER** write third-person commentary like "原文提到…", "作者这里讲了…", or robotic copy-paste templates (`生活画面: / 工程人话:`) on every item.
- **Inside-First `1 + N + 1` Splitting (Never Compress Into Outlines)**: For long chapters (e.g., 10+ sections), split cleanly into `1 + N + 1` turns (usually 3–4 turns total): Turn 1 establishes pain points (preserving multi-incident cases like `三个真实事故`), concept lineage (definition → physical specimen → tabular classification), an intuitive minimal whole-artifact look, internal parts catalog (with hooks for callbacks), and light external partner preview; Turns 2..N+1 dissect 2–3 internal components each (`定义 → 痛点 → 几种表达形式[对比表] → 最终选用形式+穿插代码/小图 → 踩坑因果 → callback`); Final turn covers code packaging/boundary (`哪些对外、哪些可换`), overall approach comparison, evolution (`本章暂不做什么` + production extensions), bounded external collaboration (`drawio` PNG), and full tests/prompts/CLI verification.
- **Preserve Cross-Chapter Milestones & Appendices**: Never drop standalone milestone syntheses (like `2.5 全景`, `9.5 全链路`) or operational appendices/runbooks—teach milestones as integration syntheses and weave checklists/runbooks into the final delivery turn.
- **Tables Everywhere for Comparisons/Categories**: Whenever contrasting options, listing endpoints, classifying states, or comparing evolution forms, **always render a clean Markdown table**.
- **Delete ONLY real noise**: AI filler, empty transitions, repetitive slogans, and bloated multi-paragraph stories. Ban corporate buzzwords ("抓手", "赋能", "底座", "颗粒度", "闭环", "本身").

---

## 4-Pass Extraction Protocol

### Pass 1: 抽骨架 (Extract the Logical Spine)
Read the entire source and map each section to 1 line:
`[第 N 节原文标题] → 它真正想回答的 1 个问题 → 核心结论`

Check for structural defects:
- **Buried Lead**: Did the teacher spend 2 pages on history before stating what the mechanism does? Move the conclusion to the **30秒全文重点骨架** at the very top.
- **Missing Prerequisite (原文跳步)**: Did Section 3 suddenly use a concept never explained in Sections 1–2? Flag it with `[原文跳步补全]` in 2 sentences right before that section.

### Pass 2: 除噪排雷 (Noise Triage Table)

| Source Pattern | What It Looks Like | Action |
| :--- | :--- | :--- |
| **AI 味套话** | “在当今大模型时代…” / “不仅是…更是…” / 空洞排比 / 每段末尾强行升华总结 | **Delete completely.** Never replace fluff with new fluff. |
| **笨重生活故事** | 300+ 字的“餐厅点菜/快递驿站/图书馆管理员”故事，引入 4 个角色和 5 条额外设定 | **Delete & replace** with a 3-item concrete technical trace (e.g., 3 tokens or 2 requests) or a ≤ 15-word analogy. |
| **术语堆砌** | 连续抛出未定义的专业词，或用“多租户行级隔离防枚举 / 幂等性令牌哈希比对 / 白名单序列化裁剪”这类压缩教科书话术解释术语 | **Dual-layer unpack on sight**: first give `[1句生活画面]`, then unpack **every sub-word of the professional term** in plain human speech ("为什么叫这个名字 + 在系统/代码里指哪一列/哪一行") — keep the real term, drop the obscurity. |
| **同义重复** | 用 4 种花哨说法重复同一件事 | **Collapse** into 1 bold **要点** sentence + 1 concrete example. |
| **核心不变量 / 边界条件** | 藏在长段落中间的真正技术约束（如 `O(N^2)` 瓶颈、锁粒度、失效条件） | **Promote** to a highlighted bullet or comparison table. |

### Pass 3: 笨重类比瘦身示范 (Before / After)

- **Bad (Bloated Teacher/AI Style)**:
  > “想象你是一家繁忙米其林餐厅的主厨，每次新来一位客人点菜，你都要把今天以前所有客人点过的菜单从头到尾重新切一遍菜、炒一遍……”（继续讲帮厨、收银员、冰箱共 300 字）
- **Good (Feynman Micro-Trace)**:
  > **一句话核心**：生成第 100 个 token 时，前 99 个 token 的 $K, V$ 矩阵其实不会变；朴素推理每步都重算前 99 个，**KV Cache 就是把这 99 行算好的 $K, V$ 存下来，新一步只算第 100 行并拼接上去。**

Notice how the good version takes 5 seconds to read, needs zero translation back to code, and reveals the exact memory-vs-compute tradeoff.

### Pass 4: 核心术语 ↔ 大白话对照表 (Notation Bridge)

Whenever dense mathematical notation or specialized engineering terms appear, include a compact bridge table:

| 原文记号 / 术语 | 大白话实质 | 在代码 / 系统里的角色 |
| :--- | :--- | :--- |
| *(Example)* $A_{ij} = \text{softmax}(\frac{q_i k_j^T}{\sqrt{d_k}})$ | 第 $i$ 个词对第 $j$ 个词的注意力占比 | 权重矩阵里的一个标量系数 |

### Pass 5: 分节随堂测验卡与大厂面试官补题 (Per-Part Quizzes & Interviewer Questions)
When the source document includes quizzes/tests (e.g., 通关测验 / 课后单选):
1. **Distribute Across Parts (按进度分节随堂考)**: Do NOT hold every quiz card until the final turn. Place each source question at the end of the **exact part where that concept becomes clear**.
2. **Preserve Verbatim (不改写原题)**: Keep source questions, options, and explanations **as-is** without rewriting them.
3. **Interviewer-Style Supplements (`[面试补充 · 单选]`, 4–5 per part)**: Combine solvable verbatim source questions with **4–5 realistic single-choice (`单选`)** questions modeled after how **internet tech-company interviewers probe understanding**, reaching **5–6 total questions per part** so learners get thorough practice (scenarios, production failure causes, ordering/concurrency races, `404 vs 403` security reasoning, sync vs async tradeoffs).
4. **Compact Interactive Cards**: In chat, render each part's **5–6 cards** in `generative_ui` (`write_file` + `<agent-embed>`, grouped into **2-card tabs** such as `01-02 | 03-04 | 05-06` with green `✓` / red `✕` instant feedback + revealed explanation, fitting cleanly `<= 450px` tall). When delivering to **Feishu Cloud Docs**, convert the quiz into a pure self-contained `<html5-block path="@./...html"/>` per `lark-doc-xml-extended-blocks.md` (strictly declaring `html-box-height-mode="auto"` and a fixed-height scrollable `.quiz-shell` container so expanding answers never clip).

---

## Output Template for Mode B (`1 + N + 1` Inside-First Across Turns)

- **Turn 1（轻览全貌：痛点 + 概念线 + 实物长相 + 内部总目录 + 外部轻认脸）**：
  1. **本章坐标 + 动态分讲路线**（1 句话定位，交代第 1 讲和后续几讲分别讲什么）；
  2. **为什么会有它**（保留原讲义具体故障/事故案例，总结痛点与价值/成本）；
  3. **前置概念血缘网**（先定义 → 再看实物 → 用表分类 → 理清关系，不无序罗列）；
  4. **它到底是什么 & 整体完整成品直观长相**（展示极简 `.py`/JSON 或表家族/配置样本，让零基础一眼看见实体形态）；
  5. **内部组成部分总目录（表 + 简图）& 先分表讲清外部实体与产物，再画主次分明的外部关系图并做全图串讲**：每个内部模块都给出“具体是什么、具体管哪块数据或防什么事故”的大白话预览，留钩子给后讲 `callback`；接着**分两张表分别解释「外部独立实体」与「过程中关键产物（checkpoint/trace 等）」**，再贴出**放大加亮当前主角、淡化灰调下游配角**的外部关系图，并在图下紧跟 1~N 步把全图连线串讲一遍；
  6. **第 1 讲随堂测验卡（5–6 题分标签页）**（本讲能答的原题 + 4~5 道大厂面试官基础/场景单选）。
- **Turn 2 ~ N+1（每次只聚焦 1~2 个零件，保持真实工程标题、新词先定义再使用、宁缺毋滥配极简流程图）**：
  1. **2 句 `callback` 锚点**：回溯前面留下来的钩子；
  2. **本讲新增基础词先翻译定义**：凡正文、图或代码里新出现的基础术语/语法/错误码（哪怕是 `dict`、类、枚举、序列化、`async`、装饰器、路由表、中间件），必须先用大白话讲明“它到底是什么 + 极简直观样例”，再进入零件；**标题仍保留真实工程词（如请求体 Schema、响应体 Schema），不发明怪异绰号，也不贴生硬“先总/后分/再总”口号标签**；
  3. **每个零件自然走齐 6 要素**：`先列清模块由哪几部分组成 → 清晰定义 → 为什么有它（痛点） → 有几种形式（对比表） → 最终选定形式与写法（代码为主；仅当有真实状态流转或调用步骤时才配节点简短干净的 drawio 小图，绝不画文字清单框墙假图） → 大白话踩坑因果 → 小结并 callback 呼应总成品`；
  4. **本讲随堂测验卡（5–6 题分标签页）**（严格只考本讲已教透的内容：涵盖至此能答的源题 + 面试官场景/原理单选）。
- **Final 1–2 Turns（工程代码架子 + 边界演进、外部全景协作与实战验收）**：
  - 若工程目录/数据模型（如内存字典记录表 + 四层拆分）与测试脚本/外部协作大图加在一起过重，**主动拆成两讲**：前 1 讲专注“工程架子拆分、数据落地与分层/方案对比”；最后 1 讲专注“边界与演进 + 站在边界看外部协作大图 + Given/When/Then 测试 + AI Coding Prompt + 验证脚本/启动命令 + 收官测验卡”。
