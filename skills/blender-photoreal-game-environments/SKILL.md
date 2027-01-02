---
name: blender-photoreal-game-environments
description: Use when building or upgrading photorealistic game environments, level modules, terrain dressing, or props with Blender and an AI coding agent, covering MCP or headless scripting, CC0 scanned PBRs from Poly Haven and ambientCG, procedural weathering, fixed-camera visual inspect-fix loops, and game-ready baking and export for UE5, Unity, and Cocos.
---

# Blender 写实级游戏场景与道具工作流 [UE5 / Unity / Cocos]

用 AI Coding Agent 驱动 Blender，产出写实级、可直接进游戏引擎的场景道具、模块化建筑、地形植被与环境模块。核心原则：**不靠纯代码基本体硬捏，不靠常数材质糊弄，全程由真实扫描素材 + 物理做旧 + 固定机位视觉自检闭环 + 游戏化烘焙导出驱动。**

## 适用场景
- 用 Blender 制作或原地升级写实级游戏场景道具、模块化建筑、地形植被与环境资产。
- 按真实尺度整理关卡模块套件：统一网格、轴心、接缝与装配间隙。
- 将 Blender 高模与程序化材质规范烘焙并导出到 **UE5、Unity 或 Cocos Creator**。

## 推荐开源工具与素材接口（全免/开源）
- **连接层**：[MCP for Blender](https://github.com/ahujasid/mcp-for-blender)（可用时执行 `codex mcp add blender -- uvx mcp-for-blender`；不可用时退回 `blender --background --python` 无头脚本）。同一时间只运行一个 Blender MCP 实例。
- **AAA 流程与独立评审**：[blender-aaa-graph](https://github.com/LimeIvy/blender-aaa-graph)（参考→建模→做旧→独立 Reviewer 盲审→减面对比）+ [LimeRay](https://github.com/LimeIvy/LimeRay)（同机位前后深度/渲染对比）。
- **工程化 Skill 集**：[blender-skills](https://github.com/7etsuo/blender-skills)（倒角、程序化做旧与贴花、烘焙、地形散布、模块化套件、导出、资产 QA；可直接替代付费做旧插件）。
- **CC0 真实扫描素材 API**：Poly Haven（`https://api.polyhaven.com/assets`）与 ambientCG（`https://ambientcg.com/api/v2/full_json`）。

## 1. 参考与预算先行
1. 收集 6–10 张同类真实照片（正面、侧面、背面、近景材质特写）存入 `refs/`。
2. 明确目标引擎（UE5 / Unity / Cocos）、观察距离、面数上限与贴图分辨率预算。
3. 若为**原地升级现有场景或道具**，先完整备份至 `backup_before_upgrade/`，并在固定机位渲染一套升级前基准图存至 `review/before/`。

## 2. 灰模比例与真实结构
1. 放入 1.8m 标尺或标准门作为尺寸参照，先做灰模四视图对比参考，比例不对绝不进材质阶段。
2. 补齐真实厚度、接缝、面板线与装配间隙；**所有可见硬边必须加符合真实工艺的倒角**，拒绝纯直角切割。
3. 模块化组件统一网格尺寸、轴心与朝向，保证拼接后无错缝、无悬空、无穿插。

## 3. 真实扫描 PBR + 物理做旧（去塑料感核心）
1. 优先通过 Poly Haven / ambientCG API 拉取 CC0 4K/8K 真实扫描 PBR（Color、Normal、Roughness、Displacement/Height、AO）并按真实世界尺寸校对平铺比例。
2. 按物理因果顺序叠加表面故事：
   - 边缘磨损（凸边，必须用噪声打散，严禁整圈等宽）
   - 局部锈蚀 / 氧化
   - 缝隙污垢（AO 遮蔽区）
   - 朝上面的自然落尘
   - 粗糙度细微扰动（**严禁单一常数粗糙度**）
   - 局部贴花（划痕、水渍、标签，方向符合重力与接触逻辑）
3. 默认做旧程度控制在「真实使用过」，而非「报废废墟」，除非参考要求。
4. 场景组织：地形起伏与侵蚀、按坡度与高度散布碎石植被、模块化组件统一网格与轴心、合理杂物打破规整感。记录散布种子与密度参数，保证可复现。

## 4. 灯光隔离排错与强制视觉反馈闭环
1. 使用真实 HDRI + 主体光；画面发假时先固定模型和材质、只换灯光对照，排除打光问题；终检使用 Cycles。
2. 每轮修改在**同一组固定机位**输出：整体四视图、灰模、线框图、侧光微距特写、换灯对比图，存至 `renders/`（带轮次号）。
3. Agent 必须亲眼检查渲染图并与参考图并排对比，在 `review/` 记录差距、原因与小步修改方案；**任何让画面变差的改动立即回退**。
4. 有条件时开启独立评审视角（不暴露制作过程，只给需求、参考图和渲染图）挑错；连续 3 轮无明显改善时停下向人汇报对比图。

## 5. 分引擎游戏化烘焙与导出规范
所有程序化材质与高模细节进引擎前必须先烘焙成贴图（Normal / AO / Curvature / Color / Roughness），并在导出后重新导入校验比例、轴心、法线、UV 与命名：

- **UE5 (`export/ue5/`)**：FBX；DirectX 法线（翻转绿通道）；ORM 通道打包（R=AO、G=Roughness、B=Metallic）；碰撞体 `UCX_` 前缀；`_LOD0..N`；静态高精模型可标注是否适用 Nanite。
- **Unity (`export/unity/`)**：FBX；OpenGL 法线；URP 金属度图（R=Metallic、A=Smoothness，AO 单独输出）；`_LOD0/1/2`。
- **Cocos Creator (`export/cocos/`)**：glTF 2.0（`.glb`）或 FBX 2020；标准金属粗糙度流程；面向移动端/小游戏严格压缩三角面数与贴图尺寸。

## 交付清单
- 最终渲染图（整体 + 近景特写）与参考图/升级前并排对比图
- 每轮视觉自检问题与修复摘要
- 面数统计、贴图分辨率与 CC0 来源清单
- 散布种子、模块网格尺寸与轴心记录
- 分引擎导出文件路径及重新导入验证结果
