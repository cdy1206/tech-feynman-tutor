# tech-feynman-tutor

面向 **大模型（LLMs）**、**后端系统（Backend Systems）** 与 **AI Agent** 的结构化费曼式技术精讲 Skill（适用于 Antigravity / Claude Code / Agent 技能体系）。

## 目录结构

```text
tech-feynman-tutor/
├── SKILL.md                             # 核心教学规范、1+N+1 分讲结构与图表/测验铁律
├── references/
│   ├── doc-digest-playbook.md           # 长文档重构精讲（Mode B）与反冗余拆解手册
│   └── domain-visual-patterns.md        # 6+1 选图矩阵、防堆积 5 律与领域交互规范
├── README.md                            # 跨设备安装与同步说明
└── .gitignore
```

## 其他设备安装与多端同步

### 1. 在新设备上安装

直接在目标设备克隆到全局 skills 目录即可生效：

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
