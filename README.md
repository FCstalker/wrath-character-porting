# wrath-character-porting

Author: FCstalker
Last updated: 2026-12-28T00:53:52+08:00

Agent Skill for porting or replacing character models, outfits, wings, headpieces,
weapons, and animations in **Pathfinder: Wrath of the Righteous** UMM mods.

This skill covers asset audits, skeleton/retarget decisions, baked-clip baking,
Unity/Owlcat material and shader handling, runtime Harmony integration,
inventory sync, validation, and safe release backups.

## When to use

触发场景：

- 给正义之怒移植/替换人物模型、头饰、羽翼、服装、武器；
- 修复透明叠影、穿模、缺面、附件滑动、物品栏不同步；
- 烘焙 `MFS2` / `SRAW` 逐帧绝对顶点动画；
- 接入 UMM / Harmony 运行时替换与物品栏同步；
- 做外观回归验证与安全发布备份。

不适用：纯 Blueprint / 职业 / 法术逻辑 Mod（请用 `wrath-mod-dev`）、
仅 Blender 美术渲染、原版数值小改。

## Install

### Agent Skills

```bash
npx skills add FCstalker/wrath-character-porting
```

### Manual

把本仓库放到你的 skills 目录，例如：

```text
skills/wrath-character-porting/
├── SKILL.md
└── references/
    └── seraphicrite-field-notes.md
```

## Repository contents

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── PUBLISHING.md
└── references/
    └── seraphicrite-field-notes.md
```

## Scope and safety

- 本仓库只包含方法论文档与案例笔记，**不包含**游戏模型、贴图、动画、UMM 包、备份或私密源码。
- 使用前请确认模型、贴图、动画、音乐等资产具有明确的修改/分发授权，并记录作者与许可证。
- 不要在本仓库内放置任何冻结备份目录、游戏本体文件或未脱敏的本地路径。

## Disclaimer / 免责声明

This is an unofficial community resource. It is not affiliated with or endorsed by Owlcat Games, Paizo, Unity, or any other game, character, or rights holder. Game titles, character names, company names, and trademarks mentioned here belong to their respective owners. This repository contains methodology notes only and does not include any game files, models, textures, animation data, logs, saves, or private source code. You are responsible for obtaining the necessary rights and permissions before using third-party models, textures, animations, or other assets.

本项目是非官方社区资料，与 Owlcat Games、Paizo、Unity 或其他游戏/角色权利人无关联。文中出现的游戏、角色、公司及商标名称归各自权利人所有。本仓库仅包含方法论文档与案例笔记，不包含任何游戏本体文件、模型、贴图、动画数据、日志、存档或私密源码。使用第三方模型、贴图、动画等资产前，请自行确认授权与许可。

## License

MIT. See [LICENSE](LICENSE).