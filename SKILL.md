---
name: wrath-character-porting
description: "Use when porting or replacing character models, outfits, wings, headpieces, weapons, or animations in a Pathfinder: Wrath of the Righteous UMM mod — asset audits, skeleton/retarget decisions, baked-clip baking, Unity/Owlcat material and shader handling, runtime Harmony integration, inventory sync, validation, and safe release backups. 触发场景：给正义之怒移植/替换人物模型、补头饰/羽翼/服装/武器、修复透明叠影或穿模、烘焙MFS2/SRAW动画、接入UMM与物品栏、做外观回归验证。"
---

# 正义之怒人物模型/附件移植

## 0. 这个 Skill 提供什么

把“新人物模型/附件移植进 Wrath UMM 外观 Mod”的经验固化为可执行流程。它覆盖：

- 源模型、骨架、贴图、动画资料的审计；
- **Wrath 原生骨架实时蒙皮**与**逐帧绝对顶点烘焙**两条路线；
- Owlcat 材质/Shader/Alpha/透明关键词的实战处理；
- UMM/Harmony 运行时替换、物品栏同步、原版清理；
- 多姿态测试与安全备份/发布。

Blueprint/职业/法术等纯逻辑 Mod 请用 `wrath-mod-dev`；本 Skill 补足它的空白（Unity资源/人物外观）。

参考案例：`SeraphicRite`（作者本地项目；本仓库不包含该项目源码、资产或备份）。历史案例与关键验收项见 `references/seraphicrite-field-notes.md`（随本仓库提供）。

---

## 1. 何时使用/不使用

用：
- 把第三人称角色/皮肤模型移植成 Wrath 的可替换人物外观；
- 给已有全替换角色增加翅膀、头饰、服装、武器或其他附件；
- 修复透明叠影、穿模、缺面、附件相对头部滑动、物品栏不同步；
- 设计/烘焙 `MFS2`/`SRAW` 等逐帧绝对顶点资产；
- 需要给 Wrath 人物 Mod 做完整回归/发布备份。

不用：
- 只加专长、法术、职业、蓝图层流程 → `wrath-mod-dev`；
- 原版数值小改 → 先考虑 ToyBox/小型 Harmony Mod；
- 仅做 Blender 美术/渲染本身 → 对应 Blender Skill。

---

## 2. 硬规则（先读，不可绕过）

1. **冻结备份只读**：如果项目已有冻结的最终备份或最终包，普通开发、构建、验收、清理不得访问、哈希、复制或修改它们。只有用户明确要求“恢复到该备份版本”时才允许从备份读取恢复，且不得修改备份本身。新任务走新版本号、新包名、独立工作副本。
2. **修改 Settings.xml 前必须确认 Wrath 已退出**：否则游戏退出会写回旧设置，测试配置实际未生效。
3. **不把未运行验证的结果称为成功**：没有实机/日志证据时只能报告静态构建、离线结果和待测项。
4. **先取得许可**：模型、贴图、动画、音乐等必须有明确的修改/分发授权；记录作者与许可证。
5. **不盲删几何**：按权重阈值或整块连通件删身体/衣服会缺面；需要全clip、多视角、边缘缓冲验证。头饰这类刚性配件必须使用与主身体同一动画源。
6. **资产/机制改动后保持旧版可回退**；不覆盖已发布最终包。正式构建前保留 `verify.ps1` 的 exit 0、源码4文件、红线0。
7. **源码编码**：Windows PowerShell 5.1 执行含中文的 `.ps1` 时必须保留 UTF-8 BOM；csproj 要把 `Backups\**\*.cs` 从 Compile 排除，verify 扫描也应排除 Backups。

---

## 3. 开工前要准备的输入

### 3.1 需求单
填清：目标角色/出处/许可、适用对象（人类女性/其他体型）、替换范围（全身/外观/仅附件）、必须保留的原版部分、动作要求、是否接受局部简化、验收底线。

### 3.2 源模型
- GLB/GLTF/FBX/BLEND，不只是无绑定 OBJ；
- 骨架层级、蒙皮权重（每顶点≤4骨骼、归一化、无未绑定点）；
- 网格分件/材质槽与用途命名：body/face/head/hair/outfit/armor/skirt/weapon/wings/headpiece/tail；
- Rest/T-pose、单位（米/厘米）、朝向、Root偏移、是否X镜像；
- 正/背/侧/斜侧参考图和局部特写。

### 3.3 贴图与材质
- 原始 Albedo/Normal/Mask/Emission/Opacity；
- 分辨率、色彩空间、Alpha语义（Opaque/Cutout/Transparent/Translucent）；
- 材质槽↔贴图图集↔网格分件映射；
- 低Alpha/半透明区域的美术意图；不要一律覆写 Alpha=255。

### 3.4 动画
- clip列表、FPS、起止帧、总帧数、循环/RootMotion；
- 当前参考实现的14段：
  `Run1/Run2/Homeguard`、`IdlePassive/Idle1_Base/Idle2_Base`、
  `Spell1_0/Spell2_0/Spell3_R/Spell3melee`、
  `Attack1/Attack2/AttackRanged1/AttackRanged2`；
- 帧数（SeraphicRite当前）：`103,103,73,48,48,63,89,25,53,53,53,53,53,53`，共870帧；
- **身体与所有刚性附件必须来自同一动画源**；不同GLB即使clip同名同帧数，Head/肩/手姿态也可能不同。

### 3.5 环境
Wrath、UMM、VS2022 BuildTools/MSBuild、.NET SDK 8.0.428、Blender、Python、ffmpeg；工程模板、`GamePath.props`、`tools/female_rig.json`、`scripts/verify.ps1`。

---

## 4. 路线选择

| 路线 | 何时用 | 代价/注意 |
|---|---|---|
| A. Wrath原生骨架实时蒙皮 | 源模型比例/骨骼能对齐 human-female，想直接使用Wrath原版动画 | 需正确重定向rest/bind、权重、装备/物品栏/渲染器生命周期；混用烘焙与实时会失控 |
| B. 逐帧绝对顶点烘焙（SeraphicRite方式） | 保留源模型及其整套自定义动作，不依赖Wrath原版动画 | 自己维护clip状态机、14段缓冲、附件同步、物品栏相位；顶点/帧数变动要同步加载器 |

SeraphicRite 的 B 路线格式：
- `MFS2`：magic + vertexCount + clipCount + rest + uv + submesh表 + 索引 + 每clip帧数 + 帧绝对顶点；
- `SRAW`：magic/version/totalVerts/parts + 每部件(名称、材质、UV、索引) + 14 clips帧。
- 当前主资产：5268顶点、7930三角、5材质、14 clips（旧翼wings_up三角运行时清空）。
- 当前附件：WingsBot/WingsMid/WingsUp/Level11（三翼+头饰）合计2431v/3680t。

---

## 5. 坐标、骨架、烘焙要点

- SeraphicRite 的 canonical 转换：`(x, z, -y) * scale`。
- 官方/aigei源常相差约100倍：官方×0.85，aigei×0.0085；官方/aigei还可能有 **X镜像** 与rest差异。记录实际使用的文件，不要默认两者可互换。
- 刚体附件绑定：若参考姿态位置 `p_ref` 在参考头骨变换 `H_ref` 下，逐帧目标= `H_target(f) * inverse(H_ref) * p_ref`。H用同一坐标系、同一metric scale。
- 动画clip顺序、动作名、帧范围必须与主体完全一致；根据主体实际动作表映射（aigei例：`Run_Homeguard`、`kayle_attack1.anm`、`Kayle_AttackRanged1.anm` 等）。
- 附加物拆分：若官方多部件共享同一材质（Level11 = Head crown + R/L肩甲 + Spine2背饰），必须按骨骼权重/连通块区分；只想固定头饰就仅保留100% Head组件。头饰167v/276t，肩甲128v/152t，背饰47v/64t。
- 验证刚性：抽样顶点对距离逐帧不变（实测曾做到2.7e-7）。
- 不信任“同名动作=同姿态”：用实际矩阵/帧数据比对。两个动作集曾出现平均7.3cm、最大25.6cm的Head姿态偏差，导致额饰滑动。

---

## 6. Owlcat 材质/Shader/Alpha 实战

### 6.1 找到真正 Shader
- `Shader.Find("Owlcat/Unlit")` 在运行时可能返回 **null**，导致材料悄悄回退到 `Owlcat/Lit` 并继承角色材质一堆关键词。
- 正确顺序：`Shader.Find` → `Resources.FindObjectsOfTypeAll<Shader>()` → 已加载 `AssetBundle.GetAllLoadedAssetBundles()` → `AssetBundle.LoadFromFile(<game>/Bundles/shaders)`，`LoadAsset<Shader>("Owlcat/Unlit")`，缓存bundle避免卸载。
- 测试/验收日志必须输出 `shader=` 与 `keywords=`。如果看到 `shader=Owlcat/Lit`，要知道实际不是Unlit。
- 可用 UnityPy 读取游戏 `Bundles/shaders` 确认 Shader 的 `m_ParsedForm`、属性和pass状态；不要靠名字猜。

### 6.2 去透明化不是只改 Alpha
- 检查真实 Shader 属性/关键词：
  `_BaseMap`、`_MainTex`、`_BaseColor`、`_Color`、`_Surface`、`_Blend`、`_Alphatest`、`_Cutoff`、
  `_SrcBlend`、`_DstBlend`、`_ZWrite`、`_ZTest`、`_CullMode`、`_DoubleSided`、`_Translucent`、
  `_OccludedObjectClip`、`_StencilRef`、`_QueueOffset`。
- Opaque设置：`SrcBlend=One`、`DstBlend=Zero`、`ZWrite=1`、`ZTest=4`、`_Alphatest=0`、`_Cutoff=0`、`Color.a=1`、`RenderType=Opaque`、`renderQueue=2000`；
  关闭 `_ALPHATEST_ON`、`_ALPHABLEND_ON`、`_ALPHAPREMULTIPLY_ON`、`_SURFACE_TYPE_TRANSPARENT`、`_TRANSPARENT_ON`、`_TRANSLUCENT`、`CUTOUT_ON`、`OCCLUDED_OBJECT_CLIP`。
- 纹理处理要同时看 `_MainTex` 和 `_BaseMap`；置255后回读 minAlpha。
- **Alpha=255可能暴露低Alpha区域里的异常底色/条带**；检查源图集低Alpha区，不要无条件全覆盖。
- 透明材质的正确性用最终shader + keywords + 回读alpha + 实机视频共同验证。

---

## 7. 运行时接入（UMM/Harmony）模式

参考实现思路（示例来自作者本地项目，源码未随本仓库提供）：
- Harmony挂在 `UnitEntityView.OnDidAttachToData`；延迟到avatar建立完成再替换；
- 隐藏原版/旧Mod Renderer：初始化时禁用 + **每帧再次抑制**（游戏会重建/启用原版Renderer）；
- 自己创建/加载资源并登记 owned objects，避免泄漏；销毁旧替换实例保持唯一实例；
- 物品栏：`DollRoom.SetAvatar` 后替换预览，保持模型、材质、动画相位同步；
- 清掉原版衣物/头发/旧MOD装备/WeaponBuff/Frost粒子；
- 不写游戏本体；只写Mod自己的目录；日志用 `Main.LogInfo`/`LogError`；
- 配置默认值放 `Settings.cs`；正式默认 `DebugLogs=false`；
- 新版本/新包名，不覆盖已完成最终包；关闭Wrath后再改部署/设置。

---

## 8. 必做验收矩阵

- 静态：Rest；IdlePassive/Idle1_Base/Idle2_Base；正/背/左/右/四个45°/俯视/仰视；近中远。
- 动作：Run1/Run2/Homeguard；Idle↔Run 0.8s、Homeguard 0.72s过渡；四Attack；四Spell；攻击/施法隔离。
- 物品栏：多次开合、DollRoom同步、换装/装备/卸下、原版清理。
- 生命周期：保存/读取、切场景、死亡/复活、暂停恢复、多单位同屏、其他Mod共存。
- 缺陷：缺面/透影/穿插/重叠面/Z-fighting/附件滑动/旧模型残影/重复实例/顶点NaN/性能。
- 日志：载入版本、顶点/三角/材质/clip数、头饰/翼数、shader名、keywords、alpha min、唯一实例=1、SeraphicRite错误=0。
- 每次验收保留：日志、截图/视频、UMM包、源码/资产、SHA256清单。

---

## 9. 已踩坑清单（直接避开）

- 用官方动作烘焙身体/附件，而主体用aigei动作：头部附件相对头滑动（SeraphicRite v1.84.8/1.84.9教训）→ 必须同一动画源。
- 把 `Shader.Find("Owlcat/Unlit")` 返回值直接使用而不检查null：回退 `Owlcat/Lit`，透明关键词残留。
- 只把Alpha设为255：漏掉 `_TRANSPARENT_ON`/`_TRANSLUCENT`/`CUTOUT_ON` 等，仍透光。
- 把原贴图低Alpha区域全部变不透明：出现暗色条带/错误羽纹；需先检查alpha语义。
- 按权重阈值盲删身体三角：胸背缺失；整块隐藏编号7/4/5/8等已证实会缺面。
- 直接全模型Catmull-Clark/Bevel/Taubin/自动QuadriFlow/开全部10材质：大变形/错乱；不要无新证据重走。
- 用不同源的动作与身体拼接：同名clip也不保证姿态一致。
- 运行时改Settings.xml：退出被写回。先关Wrath。
- 覆盖最终包/冻结备份：违反用户保护规则；新版本新包名。
- 忘记过滤 `Backups\**\*.cs` 或丢失 `.ps1` UTF-8 BOM：构建/脚本失败。

---

## 10. 交付/备份要求

- `verify.ps1` exit 0；源码4文件、红线0；11/12包条目与部署一致；`DebugLogs=false`。
- 新UMM包保留旧版回退；最终发布版必须额外冻结：包、完整源码、构建依赖、资产、部署快照、Settings、日志、截图、环境/SHA256清单、恢复说明。
- 不要在备份目录内实验；已发布最终备份只读。

---

## 11. 最短工作流

1. 需求单+许可确认；
2. 读取/审计源GLB（材质、UV、权重、动作、贴图、坐标）；
3. 决定原生蒙皮 vs 逐帧烘焙；
4. 在独立版本中烘焙/接入；日志打印资产结构与shader信息；
5. `verify.ps1` 编译 → 实机多动作/物品栏验收；
6. 记录问题→只修根因→回归；
7. 打包、更新交接、冻结。

---

## 12. 移植需求单（复制填写）

```text
版本/目标角色/来源/许可证：
适用对象与替换范围：
模型文件、骨架、Rest/T-pose、单位与朝向：
材质槽/贴图/Alpha语义对应：
动作名/帧数/FPS/循环/RootMotion：
用Wrath原生骨架实时蒙皮 还是 逐帧烘焙？
必须保留的原版部分：
参考图/验收视频：
冻结备份/新版本号/新包名：
```

SeraphicRite 案例与证据见 `references/seraphicrite-field-notes.md`；源模型授权、坐标/骨架和验收项按本 Skill 的清单准备。