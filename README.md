# tech-feynman-tutor

面向 **大模型（LLMs）**、**后端系统（Backend Systems）**、**AI Agent** 与 **分布式训练 / AI Infra** 的费曼式技术重构与精讲 Skill（适用于 Antigravity / Claude Code / Agent 技能体系）。

核心定位：以 **Mode B（已有长文/讲义/源码笔记的重构精讲）** 为主战场——先诊断原文结构与知识形态，再匹配最合适的拆解骨架（`1 + N + M`、`DataTrace / ACT` 穿透、故障破案链、工具箱与索引速查），配合直观白底配图、通俗括号注解与每讲随堂测验卡。

## 目录结构

```text
tech-feynman-tutor/
├── SKILL.md                             # v2.5 核心教学规范：Dummy-First 原生先导、现场 Q&A、Humanizer-zh 中文去AI味句法规则、事实保真、多引擎画图与跨讲契约一致性
├── references/
│   ├── doc-digest-playbook.md           # Mode B 原文诊断、1+N+M / ACT / 破案链 / 速查四类骨架、双路径指引与逐项解析出题规范
│   └── domain-visual-patterns.md        # 图/表/列表/公式出场时机、drawio/Playwright 与 Antigravity image-generator / Codex imagegen 选型及自检规范
├── README.md                            # 安装、多端同步与使用说明
└── .gitignore
```

## 其他设备安装与多端同步

### 1. 在新设备上安装

直接在目标设备克隆到 Antigravity 全局 skills 目录即可生效：

```bash
git clone https://github.com/cdy1206/tech-feynman-tutor.git ~/.gemini/config/skills/tech-feynman-tutor
```

### 2. 日常拉取更新

```bash
cd ~/.gemini/config/skills/tech-feynman-tutor
git pull --rebase
```

### 3. 本地修改后回传 GitHub

```bash
cd ~/.gemini/config/skills/tech-feynman-tutor
git status
git add .
git commit -m "chore: update skill rules"
git push
```
