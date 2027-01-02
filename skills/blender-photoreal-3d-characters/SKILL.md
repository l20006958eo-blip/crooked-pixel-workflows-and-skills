---
name: blender-photoreal-3d-characters
description: Use when building or upgrading photorealistic 3D game characters in Blender, covering parametric base meshes or image-to-3D plus retopology, 12-view head references, layered skin shading, split eye anatomy, hair curves to game hair cards, fixed studio render-inspect-fix loops, rigging, and baking or export for UE5, Unity, and Cocos.
---

# Blender 写实级 3D 人物建模与皮肤材质工作流 [UE5 / Unity / Cocos]

用 AI Coding Agent 驱动 Blender，产出写实级、可绑定、可烘焙并进入游戏引擎的 3D 人物。核心原则：**禁止从零用基本体捏人；皮肤必须分层重建；每轮修改必须在固定棚拍机位渲染并对照参考图自检；进引擎前完成绑骨、发片转换与分引擎导出。**

## 适用场景
- 制作或原地升级高细节写实人物：从参数化人体底模或图生 3D 起步，完成重拓扑、皮肤分层、眼球拆分、毛发曲线与游戏发片。
- 为已有人物补齐 12 视角头部参考对照、固定棚拍光自检与绑骨权重。
- 将人物高模、皮肤贴图与发片规范烘焙并导出到 **UE5、Unity 或 Cocos Creator**。

## 推荐开源工具与素材接口（全免/开源）
- **连接层**：[MCP for Blender](https://github.com/ahujasid/mcp-for-blender)（可用时执行 `codex mcp add blender -- uvx mcp-for-blender`；不可用时退回 `blender --background --python` 无头脚本）。同一时间只运行一个 Blender MCP 实例。
- **写实人物参考与底模**：[Ahuangs-skills](https://github.com/ruibin666/Ahuangs-skills)、[MPFB2](https://github.com/makehumancommunity/mpfb2)、[Blender Human Base Meshes](https://developer.blender.org/docs/features/asset_system/asset_bundles/human_base_meshes/)、[AnyHair](https://github.com/baitouwuya/any-hair)。
- **图生 3D 起步**：Tripo / Hunyuan3D / Rodin 生成后必须重拓扑，不得把生成网格直接当最终交付。

## 1. 参考、底模与预算先行
1. **禁止从零用基本体捏人**：从参数化人体底模（MPFB2 / Blender Human Base Meshes / DAZ）或图生 3D（Tripo / Hunyuan3D / Rodin）后重拓扑起步。
2. 准备全身三视图，以及头部 **12 视角参考**：正面、左 3/4、左侧、左后 3/4、背面、右后 3/4、右侧、右 3/4、顶视、底视、仰视 3/4、俯视 3/4。每套尽量同时具备带发、光头与灰模版本，存入 `refs/`。
3. 明确目标引擎（UE5 / Unity / Cocos）、身高、三角面预算、贴图分辨率、骨骼数与目标帧率。
4. 若为**原地升级现有人物**，先完整备份至 `backup_before_upgrade/`，并在固定棚拍机位渲染一套升级前基准图存至 `review/before/`。

## 2. 比例、头模与重拓扑
1. 按真实身高校准（成人通常约 1.6–1.9 米），单位为米，应用全部缩放与旋转。
2. 按 50mm 焦距对照 12 视角调整：整体比例 → 头型 → 头颈 → 面部大面 → 五官细节。比例或头型不对，绝不进皮肤材质阶段。
3. 重拓扑到目标面数预算，保证关节、面部、手指处有足够环形布线以支持变形；检查 UV 拉伸与接缝位置。

## 3. 皮肤分层重建
每层在固定棚拍光下单独开关验证，未通过当前层不得叠加下一层：
1. 底色
2. 分区粗糙度（T 区偏油、脸颊偏哑）
3. 高光
4. 次表面散射（SSS）
5. 毛孔与微观凹凸（优先真实皮肤高度图）
6. 血色 / 雀斑 / 瑕疵
7. 面部绒毛

基础色不得残留烘焙阴影或高光。严禁用单一常数粗糙度覆盖整张脸或全身。

## 4. 眼球拆分与毛发
1. 眼球拆分为角膜、虹膜、巩膜、泪膜与睫毛；角膜保持独立高光与折射，虹膜有真实深度，巩膜保留细微血丝与湿润感。
2. 头发先用 [AnyHair](https://github.com/baitouwuya/any-hair) 或等效毛发曲线定型，确认发际线、发旋与层次。
3. 进入游戏引擎时，将毛发曲线转为规范发片，烘焙 Alpha、法线与各向异性方向，并按引擎预算控制发片层数与透明排序。

## 5. 固定棚拍视觉自检闭环
1. 使用固定棚拍三点光或标准 HDRI 人像光；画面发假时先固定模型与皮肤、只换灯光对照，排除打光问题；终检使用 Cycles。
2. 每轮修改在**同一组固定机位**输出：全身四视图、头部 12 视角对照、灰模、线框、皮肤分层开关图、侧光毛孔特写，存至 `renders/`（带轮次号）。
3. Agent 必须亲眼检查渲染图并与参考图并排对比，在 `review/` 记录差距、原因与小步修改方案；**任何让画面变差的改动立即回退**。
4. 连续 3 轮无明显改善时停下向人汇报对比图。

## 6. 绑骨与权重
1. 骨骼来源优先级：复用目标引擎标准骨架 > 自动绑骨后人工修正 > 手工绑骨。
2. 检查肩、肘、腕、髋、膝、踝与手指权重，避免塌陷、糖果包装扭曲或服装穿插。
3. 面部使用形态键或面部骨骼，至少覆盖眨眼、张嘴、基本表情与口型所需变形。
4. 绑定后播放待机与大幅度动作预览，确认关节、眼球、睫毛与发片跟随正确。

## 7. 分引擎烘焙与导出规范
皮肤分层、微观凹凸与高模细节进引擎前必须烘焙成贴图（Color / Normal / Roughness / SSS 或等效通道 / AO），发片单独烘焙 Alpha。导出后重新导入校验比例、轴心、法线、UV、骨骼命名与蒙皮：

- **UE5 (`export/ue5/`)**：FBX 骨骼网格；DirectX 法线（翻转绿通道）；皮肤 ORM 或引擎约定通道；`_LOD0..N`；发片单独材质与透明排序；可标注是否走高精皮肤或 Groom 替代方案。
- **Unity (`export/unity/`)**：FBX；OpenGL 法线；Humanoid Avatar 骨骼映射；URP 金属度/光滑度约定；`_LOD0/1/2`；发片 Alpha Clip 或 Transparent 需实测排序。
- **Cocos Creator (`export/cocos/`)**：glTF 2.0（`.glb`）或 FBX 2020；标准金属粗糙度；面向移动端/小游戏严格压缩三角面数、骨骼数与贴图尺寸，发片层数从紧。

## 交付清单
- 最终棚拍渲染图（全身 + 头部 12 视角 + 皮肤特写）与参考图/升级前并排对比图
- 每轮视觉自检问题与修复摘要
- 面数、骨骼数、贴图分辨率与底模/生成来源清单
- 绑骨、权重与动作预览记录
- 分引擎导出文件路径及重新导入验证结果
