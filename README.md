# 歪点子工坊 · 全司可复用工作流、Skill 与全局规则库

> **Crooked Pixel Studio — Cross-AI Universal Skills, Global Rules, Templates, Tools & Specs**

本仓库沉淀北京歪点子工坊科技有限公司（Crooked Pixel）五大部门实战验证的可复用 **Skill 技能包**、**全局规则**、**自动化工具脚本**、**生产模板**与**业务规范**。

- **在线可视化浏览与预览**：https://crookedpixelhq.com/assets/
- **跨 AI 平台 100% 通用**：所有 skills/*/SKILL.md 与 global-rules/*.md 均已通过自动化校验，**零平台锁定**，可直接用于 **Cursor、Codex、ChatGPT、Gemini、Grok** 及任意通用 AI 助手。
- **100% 脱敏安全**：全库通过自动化密钥/隐私/内网路径扫描，不含任何 API Key、密码、服务器 IP 或个人隐私。

## 快速使用（发给别人也能 10 秒上手）

1. **Cursor / Codex**：将 skills/<skill-name>/SKILL.md 复制到项目的 .cursor/skills/<skill-name>/SKILL.md，或将 global-rules/*.md 写入项目规则 / AGENTS.md。
2. **ChatGPT / Gemini / Grok / 任意通用 AI**：直接打开任意 SKILL.md 或 global-rules/*.md，复制全文粘贴到系统提示词、Custom Instructions 或对话开头即可立即启用。

## 目录结构

- skills/ — 6 个跨 AI 通用 Skill 技能包（已校验可用）
- global-rules/ — 6 套跨 AI 通用全局规则包（已校验可用）
- departments/art/ — 美术视觉部（规范、质检脚本、Manifest Schema）
- departments/douyin/ — 抖音运营部（渲染/音频QC/Manim组件、钩子与评论模板、SOP）
- departments/games/ — 游戏研发部（T1–T4 离线 H5 骨架、QA 套件、JSON Schema）
- departments/hongguo/ — 红果短剧部（短剧人物简介渲染器、即梦低消耗手册、钩子库）
- departments/hr-hq/ — 人事与总办（Skill 校验器、HR CLI、治理与巡检模板）

## 已校验 Skill 一览

| Skill | 所属部门 | 核心用途 |
| :--- | :--- | :--- |
| [ai-short-drama-production](./skills/ai-short-drama-production/SKILL.md) | 红果短剧部 | 覆盖立项合规、全季定稿、180°空间轴线、首集人物简介、视觉锁定与十二项终审门禁，可直接发给任何人导入任意 AI 助手使用。 |
| [douyin-science-video-pipeline](./skills/douyin-science-video-pipeline/SKILL.md) | 抖音运营部 | 涵盖 9 大科普课题轮换、1.8s 强钩子 + 7s 二段反转、科学三门禁、9:16 与 4:3 双封面及视频↔小站自然导流闭环。 |
| [commercial-2d-art-qa](./skills/commercial-2d-art-qa/SKILL.md) | 美术视觉部 | 先对标再定标，强制纯 2D 清晰剪影、留白 ≥40%、9:16 防遮挡安全区与十项视觉交付质检，杜绝油腻厚涂和拼贴感。 |
| [douyin-minisite-multiplay-builder](./skills/douyin-minisite-multiplay-builder/SKILL.md) | 游戏研发部 | 动态轮换找隐患/调参实验/顺序拆弹/限时快判 4 类轻量玩法，强制零外链同源离线包、100% 重玩复位与移动端 QA 门禁。 |
| [interactive-review-and-delivery-gate](./skills/interactive-review-and-delivery-gate/SKILL.md) | 人事与总办 | 严格区分概念稿/隔离演示/正式实装/模拟测试/真机验证/线上生效六种状态，用真实成品和可核验证据杜绝假验收。 |
| [continuous-learning-and-asset-distillation](./skills/continuous-learning-and-asset-distillation/SKILL.md) | 人事与总办 | 反应付式学习闭环：将行业调研与开源工具链强制转化为可复用脚本、模板、门禁与 Skill，并直接反哺下一轮成品。 |

## 已校验全局规则一览

| 规则包 | 所属部门 | 核心约束 |
| :--- | :--- | :--- |
| [global-rule-poteto-working-agreements.md](./global-rules/global-rule-poteto-working-agreements.md) | 人事与总办 | 融合土豆姐（@poteto）核心工程准则与最新推文方法论的跨 AI 通用全局规则模板：覆盖执行授权、先删后加、追根因、连挂两次推翻前提、实证验收与短句直给，直接贴进 Cursor / Codex / Antigravity / Gemini / ChatGPT / Grok 即用。 |
| [global-rule-creative-studio-quality.md](./global-rules/global-rule-creative-studio-quality.md) | 人事与总办 | 适用于任意 AI 助手的系统规则包：锁定最高品质标准、六态真实性分级、对外动作授权红线与反应付式学习闭环。 |
| [global-rule-art-2d-anti-ai-slop.md](./global-rules/global-rule-art-2d-anti-ai-slop.md) | 美术视觉部 | 约束 AI 生图与视觉评审：杜绝油腻厚涂与杂乱拼贴，强制纯 2D 风格化、48px 图标清晰度、俯视战场与 9:16 防遮挡。 |
| [global-rule-douyin-content-and-growth.md](./global-rules/global-rule-douyin-content-and-growth.md) | 抖音运营部 | 强制周更覆盖 9 大科普课题、1.8s 钩子与科学三门禁一票否决、最后 3 秒自然导流小站及 9:16+4:3 双封面标准。 |
| [global-rule-minigame-design-and-qa.md](./global-rules/global-rule-minigame-design-and-qa.md) | 游戏研发部 | 规范前 10 秒零教学开玩、动态轮换 T1–T4 互动玩法、零外链离线同源包、100% 重玩复位与唯一固定试玩链接。 |
| [global-rule-hongguo-drama-production.md](./global-rules/global-rule-hongguo-drama-production.md) | 红果短剧部 | 锁定仿真人对话剧 ≤10% 旁白红线、避开同质化禁区、先定全季剧本再开拍、严守 180° 空间轴线与首集小字人物简介。 |

---
*最后同步校验时间：2026-12-28 12:10 UTC+8*
