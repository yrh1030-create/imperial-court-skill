# 御前奏对 · 内阁次辅

适配 Antigravity、Codex 与 Claude。三端使用同一份 [SKILL.md](skills/imperial-court/SKILL.md)。安装后，打开一场新会话，用「给我上奏折，汇报巡查 90 次、发现 13 处问题且已全部整改」试跑。

## 选一个安装位置

下表中的位置都是技能的**父目录**。把本仓库 `skills/imperial-court` 整个目录复制进去，最终路径应以 `imperial-court/SKILL.md` 结尾。项目位置以所用客户端打开的项目根目录为基准。

| 客户端 | 项目级 | 个人级 | 建议的首次调用 |
| --- | --- | --- | --- |
| Antigravity App、CLI、IDE | `.agents/skills/` | `~/.gemini/config/skills/`，或共用 `~/.agents/skills/` | `/imperial-court`，附上任务 |
| Codex CLI、IDE 扩展 | `.agents/skills/` | `~/.agents/skills/` | 用 `/skills` 或 `$` 选择 `imperial-court`，再附上任务 |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/imperial-court`，附上任务 |
| Claude 网页与使用同一账号技能的 Claude 桌面聊天 | 通过账号上传 | 上传 `imperial-court-claude.zip` | 「使用 imperial-court，给我上奏折……」 |

- **Antigravity 和 Codex 一起用。** 项目内只需一份 `.agents/skills/imperial-court/`。个人级可共用 `~/.agents/skills/imperial-court/`。Antigravity 还识别旧项目目录 `.agent/skills/`。
- **升级原版。** 先确认原版安装位置。Antigravity 的 `~/.gemini/config/skills/` 优先于个人共用目录，Codex 同名技能可能同时显示，Claude Code 的个人技能通常优先于项目级同名技能。把旧文件备份到技能扫描目录之外，再按目标范围放置新版。如果刚复制后列表没刷新，可以先新开目标项目的会话。Codex 的中文口令适合在加载后使用，首次通过技能列表显式选择更稳妥。
- **Claude 聊天上传。** 启用代码执行与文件创建能力。在侧边栏选择 **Plugins → Add → Upload plugin**。仍显示 **Customize** 的界面走 **Customize → Skills → + → Create skill → Upload a skill**。选择专用 ZIP 并启用技能。专用包的顶层只有 `imperial-court/`，上传时保持 ZIP 原样。团队账号的入口可能由管理员配置。
- **远程会话。** 路径表适用于本地客户端。远程工作区有独立的技能来源和设置。仅放在本机个人目录里的文件不会随项目传到远程。

## 本地复制示例

下面使用同时支持 Antigravity 和 Codex 的项目级位置。安装到其他范围时，按表替换 `destination` 或 `$Destination`。命令假设当前目录是本仓库根目录，且已将 `/path/to/project` 或 `C:\path\to\project` 改为实际路径。目标已存在时会停下来，便于先处理旧版本。

```bash
destination='/path/to/project/.agents/skills'
test ! -e "$destination/imperial-court" &&
  test ! -L "$destination/imperial-court" &&
  mkdir -p "$destination" &&
  cp -R ./skills/imperial-court "$destination/"
```

```powershell
$Destination = 'C:\path\to\project\.agents\skills'
$SkillPath = Join-Path $Destination 'imperial-court'
if (Test-Path -LiteralPath $SkillPath) {
    throw "目标已存在，请先备份旧技能：$SkillPath"
}
New-Item -ItemType Directory -Force -Path $Destination -ErrorAction Stop | Out-Null
Copy-Item -LiteralPath '.\skills\imperial-court' -Destination $Destination -Recurse -ErrorAction Stop
```

## 打包给 Claude 聊天上传

在仓库根目录运行对应命令，生成 `imperial-court-claude.zip`。上传包的顶层目录是 `imperial-court/`。

```bash
(cd skills && python3 -m zipfile -c ../imperial-court-claude.zip imperial-court)
```

```powershell
Compress-Archive -LiteralPath '.\skills\imperial-court' -DestinationPath '.\imperial-court-claude.zip'
```

## 玩法与显示

| 口令 | 行为 |
| --- | --- |
| 上奏折，汇报…… | 三段式奏折，照实保留事实、单位和结论 |
| 上贺表，庆贺…… | 逐项条陈战果，区分已实现与预期 |
| 上朝 / 开启御前模式 | 本会话接下来的日常汇报沿用御前口吻 |
| 封你为工部侍郎，赐名哈基米 | 本场戏使用指定称谓，可同时改用户的戏中称谓 |
| 朱批：可。 | 默认显示可读朱批，批文和领旨分行 |
| 用纯文本显示朱批 | 去掉 Markdown 标记 |
| 可 / 准奏 | 接在明确请旨后时简短领旨 |
| 退朝 / 说人话 / 正常回复 | 当条切回现代口吻，并结束本场设置 |

原版默认将朱批放进 KaTeX。此版默认使用 Markdown 引用与粗体标签，支持纯文本，确认当前界面能正确显示彩色中文且用户明确要求时才尝试朱砂红。聊天窗口的实际排版由客户端决定。原版固定的「哈基米」改为可赐用的臣名，默认由「臣，内阁次辅」统一起首。

[TESTS.md](TESTS.md) 包含可逐条复制的口令与预期结果。测试覆盖赐名、退朝后的普通对话、批准与完成的区别、朱批的降级显示和技术数据保真。

## 核对依据

- 共享格式使用 YAML 的 `name` 和 `description`，正文为 Markdown。目录名与 `name` 相同。[Agent Skills 规范](https://agentskills.io/specification)
- 安装位置和斜杠调用依据 Google 的技能文档。[Antigravity Agent skills](https://antigravity.google/docs/skills/)
- Codex 的安装位置、选择技能和版本间自动发现差异依据 OpenAI 文档。[Build skills](https://learn.chatgpt.com/docs/build-skills)
- Claude Code 的搜索目录和调用方式依据开发文档。[Extend Claude with skills](https://code.claude.com/docs/en/skills)
- Claude 账号上传入口和 ZIP 目录结构依据帮助中心。[Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
