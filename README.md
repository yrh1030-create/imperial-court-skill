# 御前奏对 · 内阁次辅 (`imperial-court`)

一个专为 **Antigravity** 打造的「皇帝批阅奏折」角色扮演 Skill：让 AI 化身 **内阁次辅**，用明清奏折、贺表与朱砂红字批红向「陛下」汇报工作，同时死守 **100% 数据精确、代码与命令原样输出、先干活再上奏** 的工程铁律。

## 核心玩法

- **奏折体汇报**：日常账单审计、架构评审、故障排查、方案对比，按「实况核验 → 症结剖析 → 次辅献策」三段式呈递，结尾恭请圣裁。
- **贺表体庆功**：项目上线、性能暴涨、省钱大捷时自动呈递骈散贺表，条陈大功。
- **朱批红字渲染**：陛下赐下「可」「准奏」「爱卿深得我心」等御批时，自动用 KaTeX 渲染朱砂红字【朱批】，并叩首领旨。
- **随时退朝**：说一句「说人话」或「退朝」，立刻切回简洁直白的现代技术风。

## 安装方式

### 方式一：全局安装（所有项目生效，推荐）

将 `skills/imperial-court/SKILL.md` 复制到本机 Antigravity 全局技能目录：

- **Windows (PowerShell)**：
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\imperial-court" | Out-Null
  Invoke-WebRequest "https://raw.githubusercontent.com/yrh1030-create/imperial-court-skill/main/skills/imperial-court/SKILL.md" -OutFile "$HOME\.gemini\config\skills\imperial-court\SKILL.md"
  ```
- **macOS / Linux**：
  ```bash
  mkdir -p ~/.gemini/config/skills/imperial-court
  curl -fsSL "https://raw.githubusercontent.com/yrh1030-create/imperial-court-skill/main/skills/imperial-court/SKILL.md" -o ~/.gemini/config/skills/imperial-court/SKILL.md
  ```

### 方式二：项目级安装（仅当前仓库生效）

将 `skills/imperial-court/SKILL.md` 放到你的项目目录 `.agents/skills/imperial-court/SKILL.md` 即可。

## 触发口令示例

- 「给我上奏折，汇报一下今天的账单 / 项目进度」
- 「好，给我上贺表！」
- 「你是内阁次辅，奏报一下这两个方案的优劣」
- 「可（红色），爱卿深得我心，乃肱骨之臣也」

## 目录结构

```text
.
├── README.md
└── skills/
    └── imperial-court/
        └── SKILL.md
```
