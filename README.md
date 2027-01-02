# Cross-AI Universal Skills & Global Rules

> **跨 AI 通用精品 Skill 与全局规则库（支持 Cursor / Codex / ChatGPT / Gemini / Grok）**

本仓库收录经过实战验证、100% 通用化且零内部隐私的可复用 **Skill 技能包** 与 **全局规则模板**。

- **跨 AI 平台通用**：所有 `skills/*/SKILL.md` 与 `global-rules/*.md` 均为纯净 AI 指令正文，无多余人类注释或平台锁定，可直接用于 **Cursor、Codex、ChatGPT、Gemini、Grok** 等主流 AI。
- **100% 通用脱敏**：全库通过自动化校验，不含任何私有项目名、内部账号、密钥或内网路径。

## 快速使用（推荐直接发链接让 AI 自动安装）

### 方式一：发链接给 AI 自动安装（最省事，推荐 Cursor / Codex / Grok Bot）
直接复制本仓库链接，或点进下方任意一个 `SKILL.md` / `global-rules/*.md` 复制该页链接，发给 AI 并附上一句话：

```text
请读取这个 GitHub 链接里的 Skill 或全局规则，并帮我自动安装到当前 AI 环境的 Skills / 全局规则目录：
https://github.com/l20006958eo-blip/crooked-pixel-workflows-and-skills
```

### 方式二：手动放入本地项目目录（Cursor / Codex）
- **安装 Skill**：将 `skills/<skill-name>/SKILL.md` 复制到项目的 `.cursor/skills/<skill-name>/SKILL.md`（或对应 AI 的 Skills 目录）。
- **安装全局规则**：将 `global-rules/<rule-name>.md` 的内容写入项目根目录的 `AGENTS.md` 或 `.cursor/rules/`。

### 方式三：网页版直接粘贴使用（ChatGPT / Gemini / Grok）
点开任意 `skills/<skill-name>/SKILL.md` 或 `global-rules/<rule-name>.md`，点击右上角 **Raw** 复制纯净正文，粘贴到系统提示词、Custom Instructions 或对话开头即可立即生效。

## 目录结构

- `global-rules/` — 1 套跨 AI 通用全局规则模板
- `skills/` — 12 个经过实战验证或严审筛选的跨 AI 通用 Skill 技能包

## 已校验全局规则一览

| # | 全局规则 | 核心约束 |
| :--- | :--- | :--- |
| 1 | [`global-rule-poteto-working-agreements.md`](./global-rules/global-rule-poteto-working-agreements.md) | 跨 AI 通用工程协作全局规则：覆盖执行授权、先删后加、追根因、连挂两次推翻前提、实证验收、自动理清模糊需求与短句直给，直接贴进 Cursor / Codex / Antigravity / Gemini / ChatGPT / Grok 即用。 |

## 已校验 Skill 一览

| # | Skill | 核心用途 |
| :--- | :--- | :--- |
| 1 | [`ai-3d-character-concept-to-engine`](./skills/ai-3d-character-concept-to-engine/SKILL.md) | `[UE5 / Unity / Cocos]` AI 3D 写实人物从原画到引擎实机全流程 |
| 2 | [`blender-photoreal-3d-characters`](./skills/blender-photoreal-3d-characters/SKILL.md) | `[UE5 / Unity / Cocos]` `[Blender]` 用 Blender 制作或原地升级写实级 3D 人物：参数化底模或图生 3D 加重拓扑、12 视角头部对照、皮肤分层、眼球拆分、毛发曲线转发片、固定棚拍自检、绑骨，以及分引擎烘焙导出。 |
| 3 | [`game-level-art-pcg-workflow`](./skills/game-level-art-pcg-workflow/SKILL.md) | `[UE5 / Unity / Blender]` 游戏场景搭建与地编（Level Art / PCG）通用工作流 |
| 4 | [`blender-photoreal-game-environments`](./skills/blender-photoreal-game-environments/SKILL.md) | `[UE5 / Unity / Cocos]` `[Blender]` 用 Blender 制作或原地升级写实级游戏场景、关卡模块与道具：MCP 驱动、CC0 扫描 PBR、物理做旧、固定机位视觉自检闭环，以及分引擎烘焙导出。 |
| 5 | [`cocos-minigame-production-and-hit-ops`](./skills/cocos-minigame-production-and-hit-ops/SKILL.md) | `[Cocos]` 小游戏制作、IAA 变现与爆款运营 |
| 6 | [`douyin-minisite-dev-and-viral-ops`](./skills/douyin-minisite-dev-and-viral-ops/SKILL.md) | `[H5 / WebGL]` 抖音小站 9:16 微游戏开发与爆款运营 |
| 7 | [`commercial-2d-art-qa`](./skills/commercial-2d-art-qa/SKILL.md) | 先对标再定标，强制纯 2D 清晰剪影、留白 ≥40%、9:16 防遮挡安全区与十项视觉交付质检，杜绝油腻厚涂和拼贴感。 |
| 8 | [`douyin-science-video-pipeline`](./skills/douyin-science-video-pipeline/SKILL.md) | 涵盖 9 大科普课题轮换、1.8s 强钩子 + 7s 二段反转、科学三门禁、9:16 与 4:3 双封面及视频↔小站自然导流闭环。 |
| 9 | [`ai-short-drama-production`](./skills/ai-short-drama-production/SKILL.md) | 覆盖立项合规、全季定稿、180°空间轴线、首集人物简介、视觉锁定与十二项终审门禁，可直接发给任何人导入任意 AI 助手使用。 |
| 10 | [`vertical-drama-180-axis-storyboarding`](./skills/vertical-drama-180-axis-storyboarding/SKILL.md) | 9:16 竖屏短剧工业化分镜标准：锁死空间平面轴线、10/28/62 景别节奏与防闭嘴/防多指/防乱码低返工提示词工程。 |
| 11 | [`interactive-review-and-delivery-gate`](./skills/interactive-review-and-delivery-gate/SKILL.md) | 严格区分概念稿/隔离演示/正式实装/模拟测试/真机验证/线上生效六种状态，用真实成品和可核验证据杜绝假验收。 |
| 12 | [`continuous-learning-and-asset-distillation`](./skills/continuous-learning-and-asset-distillation/SKILL.md) | 反应付式学习闭环：将行业调研与开源工具链强制转化为可复用脚本、模板、门禁与 Skill，并直接反哺下一轮成品。 |

---
*最后同步校验时间：2027-01-02 UTC+8*
