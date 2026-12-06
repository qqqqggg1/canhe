# CREDITS · 素材授权说明

## 2026-12-06 · 装备立绘

- 装备半身像基于本作炉心行者原立绘和头像，由内置 ImageGen 辅助创作。透明原稿、提示词和尺寸规则保存在 `game/art-source/ember/`，运行时文件及校验值见 `game/public/assets/ember/SOURCE.json`。

## 2026-12-06 · 界面字体

- 标题与页头使用 Canhe Display，基于郑庆科设计的 [ZCOOL QingKe HuangYou](https://github.com/google/fonts/tree/56328c01842464f3af41632473d3e9a4731b7627/ofl/zcoolqingkehuangyou)。保留标题用字和 ASCII，按照 SIL Open Font License 1.1 重新命名并压缩为 WOFF2。版权和许可随发行包附在 `licenses/CanheDisplay-OFL.txt`。
- 正文 Canhe Sans 字体补齐当前游戏文本的简体中文字形，保留 400–700 可变字重。默认正文使用 500，菜单操作与部分数值使用 600 或 700。

## 2026-11-24 · 全面视觉、立绘与特效升级

- 新增三张生态远景（`bg-cave.png` 深窟、`bg-forge-core.png` 熔炉穹顶、`bg-spire.png` 风蚀塔顶，均归一化为 480×270 RGB）及五张像素头像徽章（`hero-avatar.png` 探索者、`boss-warden.png`、`boss-abyss.png`、`boss-crucible.png`、`boss-tempest.png`，归一化为 128×128 RGBA 透明图）。原稿通过内置生图模型对齐本作 `explorer-source.png` / `forge-source.png` 风格生成，头像原稿经四边连通域抠白底并由 `game/scripts/prepare-keyart.py` 归一化记录哈希至 `game/public/assets/ember/SOURCE.json`。
- 打击特效、技能特效与界面设计参考开源项目设计范式：[deepnight/gamefeel](https://github.com/deepnight/gamefeel) 与 [deepnight/gameBase](https://github.com/deepnight/gameBase)（多层月牙斩击弧、命中十字星芒、定向带重力火花、受击闪白与挤压回弹、顿帧与震屏层级）、[00-Evan/shattered-pixel-dungeon](https://github.com/00-Evan/shattered-pixel-dungeon)（九宫格金属浮雕边框、分段条、装备品质光底）、[flareteam/flare-game](https://github.com/flareteam/flare-game) 与 [SkyAicoding/Hero-in-the-Dark](https://github.com/SkyAicoding/Hero-in-the-Dark)（延迟掉血白条、护盾叠层条、主动技冷却快捷栏）；未导入任何第三方代码或贴图文件。

## 2026-11-20 · 清晰字体版

- 界面和数字使用 Canhe Sans，标题使用 Canhe Title。两者分别基于 [Noto Sans SC](https://github.com/google/fonts/tree/869789e84da92782c144d83d69b64cec54905b5f/ofl/notosanssc) 与 [Noto Serif SC](https://github.com/google/fonts/tree/869789e84da92782c144d83d69b64cec54905b5f/ofl/notoserifsc)，遵循 SIL Open Font License 1.1。由完整字体提取项目当前用字及 ASCII，重命名并压缩为 WOFF2。正文字重保留 400–700，标题保留 700。原版权声明与许可证随发行包附在 `licenses/NotoSansSC-OFL.txt` 与 `licenses/NotoSerifSC-OFL.txt`。

## 2026-11-20 · M23 立绘优化

- 酸鳞与幽核使用内置 ImageGen 创作独立展示立绘。物种参考本作战斗帧，笔触参考本作苔团和铜翼展示图。原稿、提示词及处理方式见 `game/art-source/ember/ART-DIRECTION.md`。
- 标题和立绘底板使用 knekko（Christian Scholz）的 [Cogwheels and Gears](https://opengameart.org/content/cogwheels-and-gears) 中的 `Big/30.png`，采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 授权。发布包附作者说明 `licenses/CogwheelsAndGears-CC0.txt` 和含校验值的 `licenses/Ember-SOURCE.json`。

## 2026-11-17 · 余烬美术版新增

- 探索者、苔团、铜翼展示立绘与废墟炉心背景使用内置 `image_gen.imagegen` AI 辅助创作；M14 新增的酸鳞（`acidscale.png`）、幽核（`wisp.png`）展示立绘由 `prepare-keyart.py` 基于既有苔团、铜翼原稿做等比拉伸与亮度调色派生（384×320 RGBA）。角色身份参考本工程已有的 Superpowers CC0 角色，提示词、原图、处理流程保存在 `game/art-source/ember/ART-DIRECTION.md`；运行时源记录与哈希见 `game/public/assets/ember/SOURCE.json`，离线包附 `licenses/Ember-SOURCE.json`。新生成内容不标记为 Superpowers 原作或 CC0 原始素材。
- `prepare-keyart.py` 只做透明边界裁切、等比最近邻缩小和画布居中。展示图为独立资源，世界动作仍来自既有 CC0 帧。
- UI 参考 [Shattered Pixel Dungeon](https://github.com/00-Evan/shattered-pixel-dungeon) 的像素边框 / 按钮层级与 [Flare](https://github.com/flareteam/flare-game) 的资源栏 / 金属端饰；未引入这两个项目的代码、图像、字体或图标。
- 新增图片全部内嵌离线 HTML；全尺寸生成原稿只保存在开发工程，发布包使用归一化 PNG。

以下为之前版本的外部素材授权与历史处理记录。

本项目（工作标题：残核）使用的外部美术素材来自 Kenney 的两套 **CC0 1.0** 授权像素包，以及 Pixel-boy / Sparklin Labs 的 **Superpowers CC0** 素材库。M7 美化版的人物、宠物 / 敌人、装备图标和逐帧效果由后者替换原占位资源。
CC0 1.0 意味着素材进入公有领域，可自由用于商业与非商业用途；Kenney 建议（非强制）署名。

## 素材包

### 1. Pixel Platformer
- 作者：Kenney（www.kenney.nl）
- 来源：https://kenney.nl/assets/pixel-platformer
- 镜像：https://opengameart.org/content/pixel-platformer-0
- 许可证：Creative Commons CC0 1.0（见 `assets/kenney/License-PixelPlatformer.txt`）
- 图集规格：地砖 18×18，角色/怪物 24×24，打包版无间距

### 2. Pixel Platformer: Industrial Expansion
- 作者：Kenney（www.kenney.nl）
- 来源：https://kenney.nl/assets/pixel-platformer-industrial-expansion
- 镜像：https://opengameart.org/content/pixel-platformer-industrial-expansion
- 许可证：Creative Commons CC0 1.0（见 `assets/kenney/License-IndustrialExpansion.txt`）
- 图集规格：地砖 18×18，打包版无间距

## 本工程使用的文件清单（`game/public/assets/kenney/`）

| 文件 | 来源包 | 用途 |
|---|---|---|
| `tilemap-industrial_packed.png` | Industrial Expansion | 第一生态（工业区）的金属地面、墙砖、镂空平台、酸液表面 |
| `tilemap_packed.png` | Pixel Platformer | 心、金币、武器工具、物资箱、休息庭院的草地与植物 |
| `tilemap-characters_packed.png` | Pixel Platformer | 玩家角色（绿色圆头小人）、史莱姆占位（小型蓝色精灵）、地面守卫、飞行怪、铸炉监守（放大复用守卫精灵）、M7 苔团与铜翼宠物占位（18/19、24/25 帧） |
| `tilemap-backgrounds_packed.png` | Pixel Platformer | 背景层（暂未启用） |
| `License-*.txt` | 对应包 | 许可证副本 |

> 说明：以上均为原包文件，未做任何修改。Construct 3 示例工程、Tiled 模板与单块 Tiles 目录未纳入游戏发布目录。

M5 / M6 / M7 离线桌面包将实际使用的三张图集（基础 / 工业 / 角色）与构建脚本内嵌到 `残核.html`，像素数据保持原样；Kenney 两份许可证副本保存在发布包 `licenses/`。

## M7 美化版新增：Superpowers Asset Packs

- 作者：Pixel-boy / Sparklin Labs。
- 作者仓库：[sparklinlabs/superpowers-asset-packs](https://github.com/sparklinlabs/superpowers-asset-packs)。仓库 README 明确列明作者与 CC0 授权；许可证：[LICENSE.txt](https://github.com/sparklinlabs/superpowers-asset-packs/blob/e8674a03ab4456802f71f848c4df79eccca23f7a/LICENSE.txt)。
- 固定提交：`e8674a03ab4456802f71f848c4df79eccca23f7a`。
- 选用 `rpg-battle-system` 中 warrior2 人物与头像（含 M15 基于同源帧派生的 `hero-jump` / `hero-djump` / `hero-fall` / `hero-wallslide` / `hero-dash` / `hero-charge` 动作序列）、warrior 敌人、slime / bat、15 种装备 / 道具 / 功能按钮图标（含 `10.png` 救援药剂、`12.png` 捕捉囊、`17.png` 暂停提灯、`21.png` 背包、`34.png` 猎弓、`42.png` 成长典籍、`50.png` 宠物纹章、`75.png` 仓库宝囊、`77.png` 符文杖）、6 类逐帧 FX（含 M18 悬吊刃取用的 `4.png` 刀光），以及 `ninja-adventure/weapons/hammer.png`（图集共 189 帧、1024×768）。
- 原图保存在 `game/art-source/superpowers/`；逐文件来源 URL 与 SHA256 见 `game/art-source/manifest.json`。世界角色、宠物、图标与效果使用透明图集 `game/public/assets/superpowers/atlas.png`，运行时帧表在 `game/data/art.json`。
- 界面美化版另附 `game/public/assets/superpowers/warrior2.png`：与固定提交的 `rpg-battle-system/char/warrior2/sprite-sheet-183-123.png` 逐字节一致。标题与装备立绘由引擎直接取首帧非透明区域（34,23,112,87），没有把战斗缩略图反复放大，没有重绘或引入新作者素材；来源、SHA256 与裁切坐标记入 manifest / SOURCE.json 的 portraits 栏。
- 派生处理：按原图网格切片、固定锚点、最近邻缩放和透明图集排布，无 AI 重绘。实际 warrior2 网格宽 182（原文件名写 183），heal 条带最后一格为空，均在制备脚本中显式处理。
- 4.7 新增怪物 / 头目的图集帧（103 帧、1024×512）同样来自上述固定提交的 CC0 原图，未引入新作者或新素材：`enemy-boar` 由 warrior 帧按亮度换暖棕并压扁拉伸；`enemy-snake` 由 slime 帧换青绿并纵向拉伸；`enemy-ghost` 由 bat 帧换青白并降低透明度；`enemy-mimic` 由 warrior 帧换木棕；`boss-foreman` 由 warrior 帧换暗红并放大。均为程序化调色 / 拉伸 / 淡化，过程写在 `game/scripts/prepare-art.py` 的 `tint_sheet`，来源哈希不变，`manifest.json` / `SOURCE.json` 的 `derivation` 字段已注明。
- 4.8 第二生态（深窟）新增的图集帧（共 123 帧、1024×512）沿用同一固定提交与派生规则，未引入新作者或新素材：`enemy-venom` 由 slime 帧换紫晶色；`enemy-hurler` 由 warrior 帧换蓝紫；`enemy-dropper` 由 bat 帧换琥珀色并微调透明度；`boss-abyss` 由 warrior 帧换冰青并放大。深窟房间的钟乳石、晶簇与地砖紫蓝 tint 为本项目代码绘制 / 调色。
- 4.9 新怪与新头目扩充的图集帧（共 143 帧、1024×512）沿用同一固定提交与派生规则，未引入新作者或新素材：`enemy-mine` 由 slime 帧压扁并换熔炉橙警示色（自爆工蚁）；`enemy-junker` 由 warrior 帧换土灰并略纵向拉伸（废料掷手）；`enemy-weaver` 由 slime 帧拉伸并换晶紫色（荧噬蛛）；`boss-cannon` 由 warrior 帧放大并换炮身橙（熔铸炮手）。均为程序化调色 / 拉伸，来源哈希不变，`manifest.json` / `SOURCE.json` 的 `derivation` 字段已注明。
- 4.19 第三生态（熔炉穹顶）新增的图集帧（图集扩至 189 帧、1024×768）
- 4.20 关卡与怪物扩充新增的图集帧（图集扩至 224 帧、1024×1024）沿用同一固定提交与派生规则，未引入新作者或新素材：enemy-bulwark 由 warrior 帧加宽换钢灰（铆盾卫兵）；enemy-hook 由 warrior 帧换锈铜（吊钩工）；enemy-splitter 由 slime 帧换晶青（晶裂软泥，碎晶 shard 复用其帧缩小区分）；enemy-hymnal 由 warrior 帧瘦长换紫罗兰（缚丝祭司）；enemy-rotor 由 slime 帧压扁换赤铁（炽轮）；enemy-bellows 由 slime 帧加宽换灰蓝（风箱兽）；oss-mason 由 warrior 帧放大换熔金橙（浇铸匠）。事件房祭坛为代码绘制，不新增素材。均为程序化调色 / 拉伸，来源哈希不变，manifest.json / SOURCE.json 的 derivation 字段已注明。沿用同一固定提交与派生规则，未引入新作者或新素材：`enemy-magmaslug` 由 slime 帧压扁并换熔金橙（熔渣蠕虫）；`enemy-pendulum` 由本工程同源 `rpg-battle-system/fx/4.png` 刀光帧压窄拉长并换铁灰（悬吊刃，仅取前 3 帧实体形态）；`enemy-lens` 由 bat 帧换炽白蓝（炉心浮眼）；`boss-crucible` 由 warrior 帧放大并换熔金橙（吊炉铸主）；`boss-sentry` 由 warrior 帧放大并换铁灰蓝（穹顶哨戒）。熔炉房间的吊链、管道、阀门与熔浆槽为本项目代码绘制，熔浆渠同样用代码绘制而非对绿色酸液砖调色。均为程序化调色 / 拉伸，来源哈希不变，`manifest.json` / `SOURCE.json` 的 `derivation` 字段已注明。
- 重建：安装 Pillow 后运行 `python game/scripts/prepare-art.py`。构建 / 运行无需 Python；图集已生成并纳入工程。
- 美化版离线 HTML 内嵌该图集与人物立绘原图；发布包附 `licenses/Superpowers-CC0.txt` 和 `licenses/Superpowers-SOURCE.json`。未下载或使用第三方游戏代码。

## 运行时引擎

- Phaser：MIT 许可证。发布包附 `licenses/Phaser-MIT.txt`，原件来自工程依赖中的 `phaser/LICENSE.md`。
- 界面正文和数值使用基于 Noto Sans SC 的 Canhe Sans，标题使用 Canhe Display。两个字体均随发行包内嵌，SIL Open Font License 1.1 许可一并附带。

## M12 Android 容器与运行库

- Capacitor core / android 8.6.2、App 插件 8.1.2：MIT，版权与完整许可随 APK 放在 `assets/public/licenses/Capacitor-MIT.txt`、`Capacitor-Android-MIT.txt`、`Capacitor-App-MIT.txt`。
- AndroidX 与 Android 容器中的 Apache Cordova 兼容代码使用 Apache License 2.0，许可文本随 APK 放在 `assets/public/licenses/Apache-2.0.txt`。AndroidX 版本锁定于 `game/android/variables.gradle`。
- Phaser 的 MIT 许可与本文件同样内置于 APK 的 `assets/public/licenses/`；Kenney / Superpowers 许可继续与美术资源一同打包。应用图标和启动图为本项目新增的矢量核心图形。

## 代码与原创内容

- 全部代码、关卡布局、游戏逻辑为本项目原创。
- M17 战斗音效由 `game/src/audio/sfx.ts` 本地合成，使用项目自制的振荡波形和噪声包络。
- 初版攻击 / 冲刺 / 受击使用代码效果；M7 美化版加入上述 CC0 动作 / 斩击 / 冲击 / 状态效果，命中停顿、残影、击退和轻微镜头震动仍由本项目代码驱动。
- M6 初版装备图标采用原创像素掩模，M7 美化版换成上述完整 CC0 图标，品质保留在框线 / 落地标记 / 文字。三套实时属性与触发配置独立编写在 `game/data/sets.json`。
- M7 宠物种族、成长、技能与捕捉规则独立编写在 `game/data/pets.json`；美化版只更换帧名，存档物种 ID、成长和战斗数值兼容。
