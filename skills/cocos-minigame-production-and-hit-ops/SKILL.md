---
name: cocos-minigame-production-and-hit-ops
description: Use when building, optimizing, monetizing, or growing WeChat and Douyin mini-games with Cocos Creator, covering first-package reduction, subpackages, runtime performance, compliant IAA ad placement, retention diagnosis, direct-play and creator distribution, paid acquisition reviews, and curated Cocos tools and MCP servers.
version: "1.0"
tags: Cocos Creator, mini-game, WeChat, Douyin, performance, IAA, retention, growth, MCP
---

# Cocos 小游戏制作、IAA 变现与爆款运营 Skill

## 一、适用场景与前置输入

- **适用场景**：Cocos Creator 3.8.x 微信小游戏、抖音小游戏的开发与性能调优，以及广告变现（IAA）、留存诊断、自然流量起量和买量复盘。
- **前置输入**：工程路径、Cocos Creator 版本、目标发布平台、游戏核心玩法与关卡、构建产物、广告场景、埋点清单；运营分析还需平台后台导出的分渠道、分关卡、分广告场景数据及其统计周期。
- **基本原则**：先测量再优化，一次只改一个变量；分开发与运营阶段验收。平台规则与工具协议核验时间为 2027-01-01，提审或接入前复查官方文档。区分官方规则、官方统计与个人开发者经验；缺失数据标记为缺失，不编造 eCPM、留存基准或 ROI 门槛。各阶段判定以本项目自身历史基线与平台后台口径为准。

## 二、流程 A：首包瘦身、分包构建与真机性能调优

### 平台包体硬限制

| 平台 | 限制 |
| :--- | :--- |
| 微信 | 主包 ≤ 4M；主包 + 分包总和 ≤ 30M；单个普通分包不限制大小；单个独立分包 ≤ 4M；开放数据域目录不能设为分包 |
| 抖音 | 未分包时代码包总大小 ≤ 20MB；分包后整体 ≤ 20MB，主包 ≤ 4MB，单个分包 ≤ 20MB；开放数据域 ≤ 4MB |

- 抖音小游戏运行环境没有 BOM/DOM，只能使用 `tt` API；额外资源超出限制时通过网络下载。
- 官方文档：[微信分包加载](https://developers.weixin.qq.com/minigame/dev/guide/base-ability/subPackage/useSubPackage.html)、[微信启动优化](https://developers.weixin.qq.com/minigame/dev/guide/performance/perf-action-start2.html)、[抖音开发指南](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/guide/dev-guide/bytedance-mini-game)、[Cocos 发布到抖音小游戏](https://docs.cocos.com/creator/manual/zh/editor/publish/publish-bytedance-mini-game.html)、[Cocos 压缩纹理](https://docs.cocos.com/creator/manual/zh/asset/compress-texture.html)。

### 执行步骤

1. **基线测量**：分别构建各目标平台包，记录主包、各分包、总包体积和首屏出现时间。列出占用最大的纹理、音频、字体、代码与引擎资源。
2. **首包瘦身**：首屏依赖资源尽量留在首包，避免首屏依赖远程 CDN 导致黑屏；移除非首屏资源，减少初始代码，简化首屏逻辑以尽快渲染。启用 Cocos 初始场景分包（start-scene Asset Bundle），并将引擎原生代码（WASM/Asm.js）放入分包。WASM Brotli 能减小体积但增加解压时间，须对比下载与启动总耗时后决定是否开启。复用引擎插件（平台支持时）。
3. **纹理压缩**：微信、抖音小游戏支持 ASTC、ETC1、ETC2、PVR，推荐 ASTC，并保留 PNG 回退。画质要求较高时，2D/UI 用 ASTC 5x5、模型纹理用 6x6；要求较低时，2D/UI 用 6x6、模型用 8x8。ASTC 在开发者工具中不支持，必须真机调试。UI 大图可用 sharp 做 PNG/JPG/WebP 压缩，逐张比较压缩前后体积，变大则保留原文件；这类压缩不会减少解码时间与内存。
4. **资源整理**：合并小文件与图集，裁剪字体至实际使用字符，压缩音频，删除未引用资源和仅编辑器使用的扩展。
5. **分包下载**：按关卡或功能拆分分包，并行下载启动阶段的后续分包。微信 `wx.preDownloadSubpackage()`（基础库 3.4.9+）只下载不执行，进入时用 `wx.loadSubpackage()` 下载并执行；处理下载失败与重试。
6. **命令行构建**：用 Cocos Creator 命令行构建参数指定平台与分包，可接入持续集成；构建后必须用平台开发者工具或真机复核体积，不能只看构建日志。
7. **运行性能**：检查 DrawCall、节点数量、动态合图与内存，用运行时节点树工具定位异常节点与缓存资源；对频繁创建销毁的对象使用对象池，降低内存峰值。

### 提示词模板

```text
目标：优化 Cocos Creator 工程 {工程路径}，发布平台为 {微信/抖音}。
1. 构建并记录主包、各分包、总包体积与首屏时间作为基线。
2. 按体积列出主要资源，压缩纹理、音频和字体，合并图集，删除未引用资源。
3. 配置初始场景分包、引擎分包和关卡分包，保证首屏必需资源不依赖远程 CDN。
4. 重新构建，在开发者工具和中低端真机上检查包体、黑屏、DrawCall、内存与卡顿。
输出：优化前后包体对比表、分包清单、真机截图与剩余问题清单。
```

## 三、流程 B：IAA 广告节奏、eCPM 调优与留存诊断

### 广告合规红线

- **抖音插屏频控**：启动后前 30 秒不能展示插屏；两次插屏间隔 ≥ 60 秒；展示激励视频后，须间隔 ≥ 60 秒才能展示插屏。
- **抖音广告规范**：禁止把观看激励视频作为关卡解锁前置条件；禁止未经用户允许直接触发、强弹或强制观看广告；禁止默认勾选看广告开始游戏；禁止要求连续观看多次才给一次奖励。激励视频按钮须使用平台规定的视频广告标识。Banner 不得遮挡按钮与操作热区，主场景不摆 Banner，竖屏广告页需底部居中；禁止按钮移位造成误触。
- **微信激励视频**：基础库 2.1.0 起关闭按钮常驻，必须按 `res.isEnded` 判断是否发奖，未完整观看不发奖；可选接入服务端验证防作弊。
- 每一关都应能在不看广告的情况下通关。处理广告加载失败、展示失败和频控失败，避免阻塞游戏流程。
- 官方文档：[抖音广告小游戏运营规范](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/operation1/norms/norms)、[抖音插屏广告](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/guide/open-ability/ad/interstitial-ad)、[微信激励视频](https://developers.weixin.qq.com/minigame/dev/guide/open-ability/ad/rewarded-video-ad.html)、[微信插屏广告](https://developers.weixin.qq.com/minigame/dev/guide/open-ability/ad/interstitialAd-ad.html)。

### 广告位置与变现调优

1. **激励视频**：放在玩家主动需要帮助的时刻，如复活、失败后回退、道具用完、需要提示、结算翻倍；不要在刚进入关卡时弹出，由玩家自行选择是否观看。
2. **插屏**：只放在返回菜单、结算后离开等自然停顿点；新手前几关不弹，连续点击“下一关/再来一次”时不弹。
3. **Banner / 原生模板**：只放在结算页底部等非操作区域。
4. **工程封装**：广告场景使用稳定的场景标识（如 `reviveReward`、`doubleCoinReward`），广告位 ID 由远程配置映射；统一管理冷却、频控和标准化广告结果。
5. **eCPM 调优**：按广告类型、广告场景、渠道分别统计展示量、完成率、收入与 eCPM，只与本项目历史数据比较。优先增加玩家主动观看激励视频的合理场景；对收入低且打扰强的位置做减量实验，同时观察留存变化。
6. **个人经验参考**：上述广告位置与下文首日玩法中的难度经验，参考了 [pomodiary/wechat-minigame-skill](https://github.com/pomodiary/wechat-minigame-skill)（CC BY 4.0），仅为单款游戏经验，不可当作通用基准；引用时保留署名。

### 埋点与数据可信度

1. 上线第一天就接入埋点。事件名使用稳定英文标识，不把动态值拼进事件名；公共上下文携带平台、版本、渠道和关卡，支持批量上报。
2. 核心事件覆盖启动、首屏可玩、关卡开始、通关、失败、退出、广告入口曝光、广告点击、广告展示、广告完成、发奖、复访入口访问与分享。
3. 确认埋点上报额度是否足够。记录中的参考情况：We分析免费版每天只收 5,000 条上报且没有漏斗分析，量大时通关率会失真。额度不足时按玩家固定抽样，使比例类指标仍可用；以当前平台额度为准。

### 留存诊断

1. **统一口径**：新增留存是某日首次访问的用户在第 N 天再次访问的占比；活跃留存是某日活跃用户在第 N 天再次访问的占比。两者不能混用。分别统计次留、3 留、7 留，并按渠道和版本拆分。
2. **漏斗定位**：按关卡统计开始人数、通关率、平均尝试次数与流失点，找出首日流失最集中的关卡和广告位置。
3. **首日钩子**：检查进入游戏后的前 30 秒是否出现核心爽点。第一关要短，第二关开始给挑战；难度做成波浪，难关后接轻松关；每关写清玩家的“顿悟点”。可先用自动化试玩估难度，再用真人数据校准。若大量新玩家没到第 5 关就离开，先缩短第一关。
4. **抖音复访能力**：侧边栏复访自 2023-11-24 起纳入必接审核；抖音官方称平均提升次日留存 12%+、7 日留存 8%+。好友排行榜的官方实验数据为活跃时长 +8%、留存 +3%、新增活跃用户 +14.5%。这些是官方统计，不代表单款游戏的保证效果。另可接入订阅消息、版本更新提醒和直玩复访，比较接入前后的留存变化。参见[抖音运营指引](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/guide/minigame/operationalguidelines)。
5. **实验**：对流失最集中的位置做单变量调整，同时检查广告收入与留存，防止短期收入上升掩盖流失。

### 提示词模板

```text
目标：诊断 {微信/抖音} IAA 小游戏 {游戏名}，数据文件为 {数据路径}，周期为 {统计周期}。
1. 对照平台广告规范检查现有广告位置：{广告位置清单}，列出违规与误触风险。
2. 检查埋点完整性与上报额度，区分新增留存和活跃留存。
3. 按广告类型、场景、渠道分析展示量、收入与 eCPM；按关卡找出流失集中点。
4. 检查首局体验和复访入口，提出下一轮单变量实验。
缺少的数据直接标注，不使用外部通用基准替代本项目数据。
输出：广告位置表、分场景收入表、关卡漏斗表、留存诊断结论与实验计划。
```

## 四、流程 C：爆款起量、直玩、发行人计划与买量复盘

### 流量入口

1. **先做可传播的核心玩法**：让核心操作和结果反差能在几秒内看懂。养成、挑战或解谜的每个新机制都应能被短视频直接展示，推广画面必须与实际游戏一致。
2. **抖音推荐流直玩**：以离线收益、体力恢复、重要事件掉落等游戏内关键节点作为召回理由，分发途径分为用户订阅与平台推荐。服务端就绪状态接口响应必须 < 300ms，返回的场景必须真实就绪；返回虚假就绪状态可能导致直玩能力被封禁。参见[抖音推荐流直出 SPI 接入](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/develop/server/feed-game/open-api)。
3. **抖音发行人计划**：在“巨量星图 x 游戏发行人计划”发布推广任务，由创作者接单制作带小游戏锚点的视频。给创作者提供核心玩法、可录制的高光时刻和合规要求，按创作者及视频比较进入、首局完成与留存。参见[发行人计划简介](https://developer.open-douyin.com/docs/resource/zh-CN/mini-game/operation1/advertiser/pub/introduction)。
4. **自然入口**：配置与玩法相关的搜索关键词，接入录屏分享，利用平台冷启动流量。微信等平台的一次性新游推荐机会，放到广告已开通、留存已打磨之后再使用。
5. **直玩买量**：GameLook 记录的微信 2026 开发者大会演讲提到，微信“直玩 + 广告”场景成为 IAA 小游戏买量的主要版位之一，可作为测试渠道；是否放量仍看本项目回收数据。

### 三阶段起量漏斗

| 阶段 | 动作 | 观察指标 |
| :--- | :--- | :--- |
| 测试期 | 少量素材、小预算，验证素材与首局体验 | 曝光到进入、进入后首局完成率、前 3 关流失点、激励视频触发率 |
| 调优期 | 一次只改一个变量，如素材前 3 秒、首关长度、流失集中的关卡或广告位置 | 新增次留、3 留、人均激励视频次数的变化方向 |
| 放量期 | 留存与回收稳定后，逐步扩大投放或开启重要推荐机会 | 放量后的进入成本、留存、人均广告收入与回收；持续监控异常 |

放量时逐级增加预算。每级放量后确认留存和回收没有明显恶化再继续；若用户增长快于收入增长，暂停扩大并复查新增用户质量与广告链路。

### 买量素材复盘

1. 检查素材前 3 秒是否直接展示核心玩法或反差画面。围绕有效素材扩展不同开头、题材与操作演示。
2. 按素材记录消耗、进入成本、进入后首局完成率、次留与回收。找出“点击高但进入后流失高”的素材，判断是素材误导还是首局体验问题。
3. ROI 以平台后台的分成后收入口径计算，并注明观察周期（如 7 日、30 日）；只比较相同口径和相同周期的数据。
4. 长线参考：同一演讲提到，第 31–90 天流水占前 90 天总流水的比例大于 20%，属于微信平台定义的长线产品。以此判断是否需要加强中长期内容与召回，不能替代回收评估。
5. 是否进入下一阶段，只依据本项目自身历史基线与平台后台口径。任何投放、预算变更或对外发布，须在获得授权后执行。

### 提示词模板

```text
目标：为 {微信/抖音} 小游戏 {游戏名} 制定或复盘起量方案，当前阶段为 {测试期/调优期/放量期}。
输入：{流量入口接入情况}，{分渠道与分素材数据}，{历史基线}。
1. 检查直玩、发行人计划、搜索、录屏分享和推荐入口的接入状态。
2. 建立曝光 → 进入 → 首局完成 → 前 3 关 → 次留 → 回收的漏斗。
3. 按素材与渠道比较消耗、进入成本、首局完成率、留存和分成后 ROI，注明观察周期。
4. 给出下一轮只改变一个变量的实验，以及继续测试、调优、放量或暂停的建议与依据。
不要编造数据或套用外部门槛。
```

## 五、精选工具与 MCP 清单（2027-01-01 核验）

### P0 优先选用

| 工具 | 协议 | 用途与接入要点 |
| :--- | :--- | :--- |
| [FunplayAI/funplay-cocos-mcp](https://github.com/FunplayAI/funplay-cocos-mcp) | MIT | 首选 Cocos MCP，支持 Cocos Creator 3.8+。作为项目扩展安装并启动编辑器内 Streamable HTTP 服务，可一键配置 Cursor（`~/.cursor/mcp.json`）或 Codex（`~/.codex/config.toml`）。先用 `execute_javascript` 读取场景与项目信息，改动后截图核对；内置工作流与 UI 组装 Skill；仅编辑器期使用，不进入运行时包 |
| [HappyLifeOk/cc-3-8-x-mcp](https://github.com/HappyLifeOk/cc-3-8-x-mcp) | Apache-2.0 | Cocos Creator 3.8.x；`cocos-mcp-cli` 可离线读写 Prefab、动画与图片 `.meta`，批量修改前先用 `fix-meta --dry-run` 等预览方式确认 |
| [HappyLifeOk/cocos-mcp-gateway](https://github.com/HappyLifeOk/cocos-mcp-gateway) | Apache-2.0 | 上一工具的配套全局网关，统一路由多个编辑器实例；扩展本身不是 MCP Server，客户端只注册该全局网关，不再配置项目级 `/mcp`。Star 较少，接入前检查代码 |
| [zhitaie/mini-game-workflow](https://github.com/zhitaie/mini-game-workflow) | Apache-2.0 | TypeScript 工程骨架，含 Cocos Creator 3.8.8 样例与微信小游戏适配；`AdManager` 管理广告场景、冷却、频控与远程广告位映射，`AnalyticsManager` 管理公共上下文、批量上报与事件命名 |
| [VaJoy/wx-minigame-helper](https://github.com/VaJoy/wx-minigame-helper) | MIT | 微信小游戏知识库，含 2026-08 抓取的 1,217 篇官方文档与 API 类型声明，覆盖分包、广告变现、排行榜和性能排查；时效性内容以最新官方文档为准 |
| [lovell/sharp](https://github.com/lovell/sharp) | Apache-2.0 | Node 图片压缩与格式转换；Cocos 官方压缩纹理文档说明 PNG/JPG/WebP 压缩使用 sharp |

引擎源码参考：[cocos/cocos-engine](https://github.com/cocos/cocos-engine)（MIT）。

### P1 按需补充

| 工具 | 协议 | 用途与限制 |
| :--- | :--- | :--- |
| [harady/cocos-creator-mcp](https://github.com/harady/cocos-creator-mcp) | MIT | 备选 Cocos MCP，可构建项目；README 写明支持 Cursor，未提 Codex；最近推送为 2026-09 |
| [VaJoy/douyin-minigame-helper](https://github.com/VaJoy/douyin-minigame-helper) | MIT（代码与原创内容） | 抖音 Cocos 发布、直玩与运营文档整理；Star 仅 7 |
| [wechat-miniprogram/minigame-api-typings](https://github.com/wechat-miniprogram/minigame-api-typings) | MIT | 微信官方组织维护的小游戏 API TypeScript 类型声明 |
| [potato47/ccc-devtools](https://github.com/potato47/ccc-devtools) | MIT | 运行时查看与修改节点树、可视化缓存资源，排查 DrawCall；最近推送为 2026-04 |
| [lizhiyao/sentry-miniapp](https://github.com/lizhiyao/sentry-miniapp) | MIT | 微信、抖音、快手小游戏异常与会话监控，可选帧率与卡顿统计 |

## 六、高危淘汰与避坑提醒

| 工具 | 不采用的原因 |
| :--- | :--- |
| `DaxianLee/cocos-mcp-server` | 无 LICENSE 文件，README 写明“不得用于商业用途或转售”；Star 虽高也不能用于商业项目 |
| `oscargzh/wechat-minigame-publisher-skill` | 无 LICENSE；包含打乱逻辑、注入废代码以降低相似度的改造步骤，存在规避审核和作弊风险 |
| `chenShengBiao/cocos-ai-mcp` | 虽为 MIT，但只有 LICENSE 与 README，没有代码 |
| `firekula/mcp-bridge` | AGPL-3.0，且面向旧版 Cocos Creator 2.4.x |
| `caravanglory/cocos-mcp-server`、`RomaRogov/cocos-mcp`、`firekula/mcp-inspector-bridge`、`wyb10a10/cocos_creator_framework`、`VastStarryRiver/MeteorWish`、`threeaus/minigame-skills`、`cocos/cocos-example-process-build-textures`、`deepkolos/three-platformize`、`dntzhang/cax`、`smoudjs/playable-template-pixi`、`turbokirichenko/pixijs-typescript-vite-template` | 无 LICENSE，不纳入商业流程 |
| `ineo6/mp-ci`、`Leo501/awesome-CocosCreator` | 停更超过两年 |
| `twodog-tt/cocos-minigame-forge`、`Amition/minigame-engine`、`tinyfizz/fizzjs` | Star 过少，成熟度不足 |
| `growthbook/growthbook`、`PostHog/posthog` | 暂缓；混含企业版专有许可，自托管须区分开源目录与企业目录 |

引入任何工具前，读取当前 LICENSE 原文和实际文件树，确认存在可运行代码、协议允许商用且匹配项目引擎版本。不要通过混淆逻辑或注入废代码规避相似度检测或平台审核。

## 七、验收 Checklist

- [ ] 微信包主包 ≤ 4M、总包 ≤ 30M、单个独立分包 ≤ 4M；抖音包主包 ≤ 4MB、总包 ≤ 20MB（按实际发布平台检查）
- [ ] 已在开发者工具和至少一台中低端真机上复核包体，首屏无长时间黑屏，无明显卡顿
- [ ] ASTC 纹理已真机验证，PNG 回退可用；图片压缩后未出现体积反增
- [ ] 分包下载、失败重试正常；抖音包未使用 BOM/DOM
- [ ] 抖音插屏满足启动后 30 秒内不展示、插屏间隔 ≥ 60 秒、激励视频后 ≥ 60 秒
- [ ] 所有激励广告由玩家主动选择，微信激励视频按 `res.isEnded` 发奖，不看广告也能通关
- [ ] Banner 不遮挡操作区，广告加载失败不阻塞游戏
- [ ] 上线前已接入埋点，新增留存与活跃留存分开统计
- [ ] 抖音侧边栏复访已接入并验证；若接入直玩，服务端响应 < 300ms 且就绪状态真实
- [ ] 运营报告区分官方数据、个人经验与本项目实测，ROI 口径和观察周期一致
- [ ] 未使用淘汰清单中的工具，所用工具与素材许可证已登记

## 八、标准交付输出

1. 包体优化前后对比表、分包清单、真机截图与性能问题清单。
2. 广告位置表、埋点字典与广告合规检查记录。
3. 分场景收入表、关卡漏斗表和留存诊断结论。
4. 流量入口接入清单、阶段漏斗表、素材复盘表、实验计划与放量建议。
5. 工具与素材许可证登记表。
