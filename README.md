# Cross-AI Universal Skills & Global Rules

> **跨 AI 通用精品 Skill 与全局规则库（支持 Cursor / Codex / ChatGPT / Gemini / Grok · 不支持 Claude）**

本仓库收录经过实战验证、100% 通用化且零内部隐私的可复用 **Skill 技能包** 与 **全局规则模板**。

- **在线可视化浏览与一键复制**：[007 素材与工作流库](https://crookedpixelhq.com/assets/)
- **跨 AI 平台通用**：所有 `skills/*/SKILL.md` 与 `global-rules/*.md` 均为纯净 AI 指令正文，无多余人类注释或平台锁定，可直接用于 **Cursor、Codex、ChatGPT、Gemini、Grok** 等主流 AI（不提供 Claude 适配）。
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

- `skills/` — 11 个经过实战验证或严审筛选的跨 AI 通用 Skill 技能包
- `global-rules/` — 6 套跨 AI 通用全局规则模板（含 Poteto 风格工程协作全局规则）

## 已校验 Skill 一览

| Skill | 核心用途 |
| :--- | :--- |
| [`ai-short-drama-production`](./skills/ai-short-drama-production/SKILL.md) | 覆盖立项合规、全季定稿、180°空间轴线、首集人物简介、视觉锁定与十二项终审门禁，可直接发给任何人导入任意 AI 助手使用。 |
| [`douyin-science-video-pipeline`](./skills/douyin-science-video-pipeline/SKILL.md) | 涵盖 9 大科普课题轮换、1.8s 强钩子 + 7s 二段反转、科学三门禁、9:16 与 4:3 双封面及视频↔小站自然导流闭环。 |
| [`commercial-2d-art-qa`](./skills/commercial-2d-art-qa/SKILL.md) | 先对标再定标，强制纯 2D 清晰剪影、留白 ≥40%、9:16 防遮挡安全区与十项视觉交付质检，杜绝油腻厚涂和拼贴感。 |
| [`douyin-minisite-multiplay-builder`](./skills/douyin-minisite-multiplay-builder/SKILL.md) | 动态轮换找隐患/调参实验/顺序拆弹/限时快判 4 类轻量玩法，强制零外链同源离线包、100% 重玩复位与移动端 QA 门禁。 |
| [`interactive-review-and-delivery-gate`](./skills/interactive-review-and-delivery-gate/SKILL.md) | 严格区分概念稿/隔离演示/正式实装/模拟测试/真机验证/线上生效六种状态，用真实成品和可核验证据杜绝假验收。 |
| [`continuous-learning-and-asset-distillation`](./skills/continuous-learning-and-asset-distillation/SKILL.md) | 反应付式学习闭环：将行业调研与开源工具链强制转化为可复用脚本、模板、门禁与 Skill，并直接反哺下一轮成品。 |
| [`vertical-drama-180-axis-storyboarding`](./skills/vertical-drama-180-axis-storyboarding/SKILL.md) | 9:16 竖屏短剧工业化分镜标准：锁死空间平面轴线、10/28/62 景别节奏与防闭嘴/防多指/防乱码低返工提示词工程。 |
| [`ai-3d-character-concept-to-engine`](./skills/ai-3d-character-concept-to-engine/SKILL.md) | AI 3D 人物从原画到引擎实机的七步全流程：分层原画、图像转 3D 与 PBR、重拓扑、绑骨与权重传递、布料与毛发、引擎组装及 60fps 实机质检，附精选工具与 MCP 清单。 |
| [`game-level-art-pcg-workflow`](./skills/game-level-art-pcg-workflow/SKILL.md) | 游戏场景搭建与地编（Level Art / PCG）通用工作流：白盒到精模替换闭环、程序化地貌与建筑导入规范、PBR 材质与光照批量质检，附 UE / Unity / Blender P0 工具清单与协议避坑提醒。 |
| [`cocos-minigame-production-and-hit-ops`](./skills/cocos-minigame-production-and-hit-ops/SKILL.md) | Cocos Creator 微信/抖音小游戏全链路：首包瘦身与分包调优、IAA 广告合规与留存诊断、直玩/发行人/买量起量复盘，附 P0 工具与高危避坑清单。 |
| [`douyin-minisite-dev-and-viral-ops`](./skills/douyin-minisite-dev-and-viral-ops/SKILL.md) | 抖音小站 9:16 竖屏实时互动微游戏开发与爆款运营：首屏秒开、竖屏/宽屏绝对居中、审核合规红线、进入/停留/互动/分享复盘与精选工具模板。 |

## 已校验全局规则一览

| 全局规则 | 核心约束 |
| :--- | :--- |
| [`global-rule-poteto-working-agreements.md`](./global-rules/global-rule-poteto-working-agreements.md) | 融合土豆姐（@poteto）核心工程准则与最新推文方法论的跨 AI 通用全局规则模板：覆盖执行授权、先删后加、追根因、连挂两次推翻前提、实证验收与短句直给，直接贴进 Cursor / Codex / Antigravity / Gemini / ChatGPT / Grok 即用。 |
| [`global-rule-creative-studio-quality.md`](./global-rules/global-rule-creative-studio-quality.md) | 适用于任意 AI 助手的系统规则包：锁定最高品质标准、六态真实性分级、对外动作授权红线与反应付式学习闭环。 |
| [`global-rule-art-2d-anti-ai-slop.md`](./global-rules/global-rule-art-2d-anti-ai-slop.md) | 约束 AI 生图与视觉评审：杜绝油腻厚涂与杂乱拼贴，强制纯 2D 风格化、48px 图标清晰度、俯视战场与 9:16 防遮挡。 |
| [`global-rule-douyin-content-and-growth.md`](./global-rules/global-rule-douyin-content-and-growth.md) | 强制周更覆盖 9 大科普课题、1.8s 钩子与科学三门禁一票否决、最后 3 秒自然导流小站及 9:16+4:3 双封面标准。 |
| [`global-rule-minigame-design-and-qa.md`](./global-rules/global-rule-minigame-design-and-qa.md) | 规范前 10 秒零教学开玩、动态轮换 T1–T4 互动玩法、零外链离线同源包、100% 重玩复位与唯一固定试玩链接。 |
| [`global-rule-hongguo-drama-production.md`](./global-rules/global-rule-hongguo-drama-production.md) | 锁定仿真人对话剧 ≤10% 旁白红线、避开同质化禁区、先定全季剧本再开拍、严守 180° 空间轴线与首集小字人物简介。 |

---
*最后同步校验时间：2027-01-01 UTC+8*
