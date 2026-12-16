# 游客岛的kjs魂石（vis_kubejs_soulstone）

用 KubeJS 的启动脚本创建「我的魂石」魂石：材质、属性、能力、复合继承、自动配方，全部由整合包作者在脚本里定义，不需要写 Java。

- **模组 id**：`vis_kubejs_soulstone`
- **前置**：`mine_fargo`（我的魂石）1.4.3+、`kubejs` 2001.6.5+；`curios` **可选**（有它时 KJS 魂石自动可装备到魂石栏，我的魂石自身 1.4.3 仍依赖 Curios）
- **版本**：1.0.3（Minecraft 1.20.1 / Forge 47.x）· 详见文末[版本记录](#13-版本记录)

> 英文索引见 [README.en_us.md](README.en_us.md)。

---

## 目录

1. [快速开始](#1-快速开始)
2. [创建普通魂石](#2-创建普通魂石)
3. [能力系统](#3-能力系统)
4. [复合魂石](#4-复合魂石)
5. [服务端事件 SoulStoneEvents](#5-服务端事件-soulstoneevents)
6. [Java API（给其它模组）](#6-java-api给其它模组)
7. [与「我的魂石」的兼容](#7-与我的魂石的兼容)
8. [语言键与本地化](#8-语言键与本地化)
9. [已知限制](#9-已知限制)
10. [常见错误](#10-常见错误)
11. [文件结构](#11-文件结构)
12. [调试命令与配置](#12-调试命令与配置)
13. [版本记录](#13-版本记录)

---

## 1. 快速开始

### 1.1 启动脚本

`kubejs/startup_scripts/soul_stones.js`：

```js
StartupEvents.registry('item', event => {
  event.create('vis_soulstone:visitor0_soul_stone', 'soul_stone')
    .template('block')
    .tint('#8bf484')
    .descColor('#8bf484')
    .attribute('minecraft:generic.attack_damage', 10, 'addition')
    .attribute('minecraft:generic.attack_damage', 0.1, 'multiply_base')
    .attribute('minecraft:generic.max_health', 0.9, 'multiply_total')
    .ability('attack').chance(0.1).damageMultiply(1.1).end()
})
```

### 1.2 语言文件

`kubejs/assets/vis_soulstone/lang/zh_cn.json`：

```json
{
  "item.vis_soulstone.visitor0_soul_stone": "游客0魂石",
  "tooltip.vis_soulstone.visitor0_soul_stone.desc": "增加10点攻击伤害与10%攻击伤害，但最大生命值变为原本的0.9倍；造成伤害时有10%概率造成额外10%伤害。"
}
```

### 1.3 结果

- 物品出现在「游客岛的kjs魂石」创意标签页里；
- 可以装备到「我的魂石」的魂石栏（有 Curios 时自动支持，无需任何设置）；
- 能力与属性自动被**伊始之魂**继承；
- 可以放进**箱子魂石 / 末影箱魂石**；
- 在 **Alt+K** 的魂石设置界面里可以单独开关它的「能力」与「属性」；
- 提示文本在能力被关闭后自动置灰。

---

## 2. 创建普通魂石

```js
event.create('<命名空间>:<路径>', 'soul_stone')
```

### 2.1 id 规则（强制）

路径**必须以 `_soul_stone` 结尾**，例如 `vis_soulstone:visitor0_soul_stone`。

「我的魂石」的 `SoulSettings` 只接受这种命名的魂石，否则无法获得局内开关、伊始之魂继承与箱子兼容。命名不合规会在启动时抛出带说明的错误。

不能使用 `empty_soul_stone`、`chest_soul_stone`、`ender_chest_soul_stone` 这三个路径（与「我的魂石」保留物品冲突）。

### 2.2 材质

三种方式，**优先级：`icon` > `template` > 复合默认动画**。

| 方法 | 说明 |
|---|---|
| `.template('block')` | 使用内置灰度模板，配合 `.tint(...)` 染色 |
| `.tint('#8bf484')` | 模板染色，支持 `'#rgb'`、`'#rrggbb'`、`'#aarrggbb'`、`0xrrggbb`、`0xaarrggbb` |
| `.icon('ns:item/foo')` | 使用 `kubejs/assets/ns/textures/item/foo.png` 的自定义纹理（不染色） |
| `.descColor('#8bf484')` | 能力描述行的颜色；不写时跟随 `tint`，都没写则灰色 |

模板会被**自动发现**，不需要登记：只要 PNG 文件名以 `default_soul_stone_` 开头即可。

- 内置模板在模组的 `assets/vis_kubejs_soulstone/textures/item/template/` 下（英文路径，不要改成中文目录）；
- **新增模板**：把 `default_soul_stone_<模板名>.png` 放到
  `kubejs/assets/<任意命名空间>/textures/` 下的任意位置即可（例如
  `kubejs/assets/vis_soulstone/textures/item/template/default_soul_stone_shield2.png`），
  重启后自动登记为模板 `shield2`，不需要改模组；
- 模板名 = 文件名去掉 `default_soul_stone_` 前缀和 `.png` 后缀；
- 同名模板以 `kubejs/assets` 里的为准，可以覆盖内置模板；
- 模板应是灰度图（工具会按 `tint` 颜色相乘染色），尺寸建议 17×17，与内置模板一致；
- 模板文件要随整合包同时发给**客户端与服务端**；
- 没被扫描到的模板**不会中断脚本**：会按约定路径
  `vis_kubejs_soulstone:item/template/default_soul_stone_<名字>` 解析（因此资源包里的同名贴图也能用），
  并在日志里告警一次。若看到紫黑格，说明该约定路径下没有贴图。

**全部 49 个内置模板名**：

```
arrow         axe           ball          banana        block
bone          boots         bottle        bow           bowl
bullet        chestplate    colorful      creeper       crossbow
dragon        egg           emerald       exclamation   eye
fire          hat           heart         helmet        hoe
horse         ingot         jelly         legging       lightning
monstrosity   none          note          pickaxe       pig
pot           question      rod           shield        shovel
shulker       silverfish    skeleton      staff         sword
trident       villager      x             zombie
```

> 1.0.3 最终版：`ingot` 模板画面更新（轮廓不变）；新增 `colorful`（彩色原图，建议 `.tint('#ffffff')` 保持原色）、`hat`、`note`。

写错模板名**不会**中断启动：会在日志里告警一次，并按约定路径解析（贴图不存在时显示紫黑格）。

> 提示：`SoulStone.templates()` 可以在脚本里取到扫描到的模板列表，`SoulStone.triggers()` 可以取到全部触发器名。

### 2.3 属性

```js
.attribute('minecraft:generic.attack_damage', 10, 'addition')
.attribute('minecraft:generic.attack_damage', 0.1, 'multiply_base')
.attribute('minecraft:generic.max_health', 0.9, 'multiply_total')
```

- 第一个参数是**属性注册名**（原版或任意模组的属性都可以，例如 `irons_spellbooks:spell_power`）。
- 第三个参数是运算方式：

| 写法 | 对应 |
|---|---|
| `addition` / `add` / `flat` | `ADDITION` |
| `multiply_base` / `base` | `MULTIPLY_BASE` |
| `multiply_total` / `total` / `multiply` | `MULTIPLY_TOTAL` |

属性**不在启动脚本阶段校验**：KubeJS 启动脚本执行时，各模组的注册表还没有填充完毕，因此任何"检查属性是否存在"的做法都会误伤模组属性。属性会在运行期（装备/计算属性时）才解析，所以：

- 任意模组的属性都可以直接写 id，不需要该模组先于本模组加载；
- 如果 id 写错、或对应模组未安装，该条属性会在运行期被**跳过**，并在日志里打印一次
  `属性 xxx 不存在（对应模组未安装或 id 写错），该条属性已跳过`，**不会**导致启动失败或脚本中断。

属性数值与「我的魂石」原生魂石一样，走 Curios 的属性修正，装备/卸下立即生效。

**条件属性 / 动态属性**

```js
// 条件：手持剑时 +5 攻击
.attributeWhen('minecraft:generic.attack_damage', 5, 'addition',
               ctx => ctx.mainhandTag('minecraft:swords'))

// 动态：每有一枚生效魂石 +2 最大生命
.attributeDynamic('minecraft:generic.max_health',
                  ctx => ctx.activeStones().size() * 2, 'addition')

// 动态 + 条件
.attributeDynamicWhen('minecraft:generic.attack_damage',
                      ctx => ctx.attribute('minecraft:generic.attack_damage') * 0.1,
                      'addition', ctx => ctx.isSneaking())

// 该魂石动态属性的刷新间隔（默认 20 tick）
.attributeInterval(10)
```

- 静态 `attribute(...)` 仍走 Curios，装备/卸下立即生效；
- 动态/条件属性由本模组每 `attributeInterval` tick 重算一次（按实体相位分散），卸下/失效后自动移除；
- 刷新时可以用 `ctx.attribute / inventory / curio / tag` 等任意查询；
- 只在服务端生效，工具提示不显示动态数值。

### 2.4 能力

```js
// 声明式：可读、可继承
.ability('attack').chance(0.1).damageMultiply(1.1).end()

// 内联 JS：任意复杂逻辑
.ability('hurt', ctx => {
  if (ctx.chance(0.1)) ctx.heal(2)
})
```

- `.ability(trigger)` 返回 `AbilityBuilder`，链式配置后必须用 **`.end()`** 回到魂石构造器。
- `.ability(trigger, callback)` 直接返回魂石构造器，可以继续链式调用。
- 两种写法可以混用，同一个触发器上可以挂多条能力。

### 2.5 彩蛋魂石（可选）

给魂石调用 `.easterEgg()` 即可把它标记为**彩蛋魂石**。不调用就是普通魂石，**绝不会自动变成彩蛋魂石**。

```js
event.create('vis_soulstone:secret_soul_stone', 'soul_stone')
  .template('eye')
  .tint('#ff66cc')
  .descColor('#ff66cc')
  .easterEgg()
  .attribute('minecraft:generic.max_health', 2, 'addition')
  .ability('attack', ctx => { ctx.heal(1) })
```

- 彩蛋魂石的**属性与能力不会被伊始之魂继承**；
- 直接装备、放进箱子 / 末影箱时仍然正常生效，也仍然出现在 Alt+K 列表里（可以单独开关）；
- `.easterEgg(false)` 可显式取消。

**彩蛋继承魂石（继承彩蛋魂石的复合魂石）的注册规则：**

- 它自己必须也声明 `.easterEgg()`；
- 它继承的**每一个**魂石都必须是彩蛋魂石（不能继承我的魂石原生魂石、也不能继承普通 KJS 魂石）；
- 反过来，**非彩蛋的复合魂石也不能继承彩蛋魂石**（否则彩蛋能力会经由它被伊始之魂继承）；
- 违反规则时该魂石**不会被注册**：不进物品注册表、不进我的魂石开关列表、不写入 `curios:soul_stone` 标签、不生成配方；
  启动日志会打印 `彩蛋魂石规则校验失败，魂石 xxx 不会被注册：<具体原因>`，其它魂石不受影响；
- 彩蛋继承魂石可以继续继承别的彩蛋继承魂石（递归彩蛋链合法），但不能继承自己或形成环（通用继承规则）。

### 2.6 通用渲染 loader、宇宙星光遮罩与顶层覆盖（可选，可与无尽贪婪联动）

魂石可以给物品模型挂任意 Forge 模型 loader，用来调用其它模组的渲染效果。最典型的用法是
**Re-Avaritia（无尽贪婪：重生）的宇宙星光**：

```js
event.create('vis_soulstone:infinity_soul_stone', 'soul_stone')
  .template('hat')
  .tint('#ffffff')
  .renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
  .renderMaskPreset('inside')
```

- 第一个参数是 loader 完整 id（`命名空间:路径`）；
- 第二个参数是配置 JSON 字符串（必须是对象），会**原样合并进模型根对象**；也支持对象写法
  `.renderLoaderJson('avaritia:cosmic', { cosmic: { mask: '#mask' } })`；
- 配置里可用两个占位符：
  - `#mask`：遮罩纹理（按下面的规则生成或取得）；
  - `#icon`：最终基础图标纹理（使用了 `.renderBaseOverlay()` 时是合成后的图标）；
- 其余配置原样透传。

**先理解 Avaritia 宇宙星光的实际行为**（决定了"保留边框"要怎么做）：

- loader **先画基础图标，再画星空**（星空永远在图标之上）。Avaritia 本身没有"画完星空再叠一层"的模型配置；
  本模组额外提供一个**可选的客户端 Mixin**：给魂石加 `.renderTopOverlay(...)` 后，会在 Avaritia 的模型画完星空/光晕后再画一层覆盖图（见下文"顶层覆盖"）；
- 星空的透明度是 `col.a *= mask.r * opacity`：遮罩只读**红色通道**（R），不读 alpha、也不读彩色；
- 仅靠遮罩实现"边框内星空"时：让**遮罩只在内部有值**（例如 `inside`），边框由**基础图标本身**提供；但灰阶遮罩会让星空按 R 值半透明，且遮罩只能限制星空出现范围，不能把边框画在星空之上。要得到"边框/图案完全盖在星空上方"的观感，请用 `.renderTopOverlay()`；
- 不写遮罩选项时，遮罩默认按整颗图标轮廓生成（旧行为，整颗石头都会是星空）。

**内置遮罩预设**（位于 `assets/vis_kubejs_soulstone/textures/mask/render/`，17×17）：

| 预设名 | 形状 |
|---|---|
| `inside` | 外框以内全部（最常用的"边框内星空"） |
| `border` | 只有外框（星空只在边框上；遮罩本身较暗，星空偏淡） |
| `thick_frame` | 粗外框 |
| `stent` | 外框 + 中间条（33 像素） |
| `nobone` | 除中间条外的全部 |
| `colorful_inside`、`colorful_border`、`colorful_thick_frame`、`colorful_stent`、`colorful_nobone` | 同形状的彩色版本（适合做顶层覆盖或基础叠加图，见下） |

- 预设会**按当前图标轮廓自动裁剪**，不会把星空画到图标外面；
- 这批预设与 1.0.3 内置新模板 `colorful` / `hat` / `note` / `ingot` 的轮廓逐像素配套；
- 遮罩会同时写进模型 `textures`，保证被图集拼接（否则 loader 找不到 sprite）。

**自定义遮罩 / 挖空 / 基础叠加（玩家自行放图）**：

- 把 PNG 放到 `kubejs/assets/<任意命名空间>/textures/` 下，代码里用 `'命名空间:路径'`
  （不含 `textures/` 前缀、不含 `.png`）。例如
  `kubejs/assets/mypack/textures/mask/item/my_stone_glow.png` → `'mypack:mask/item/my_stone_glow'`；
- 需要参与裁剪/内缩/挖空/叠加处理的自定义图，必须能被生成阶段读取（放在 `kubejs/assets/<命名空间>/textures/...` 或随模组 jar 提供；仅存在于第三方资源包的图无法在生成阶段读取，会被跳过并在客户端日志告警一次）；纯 `.renderMask('ns:path')` 原样使用时不在此限；
- `.renderMask('命名空间:路径')`：完全自定义遮罩（原样使用，不按轮廓裁剪、不做预设裁剪）；
- `.renderMaskPreset('inside')`：使用内置预设；参数含冒号时按自定义路径处理（等同 `.renderMask`）；
- `.renderInset(n)`：把遮罩向内腐蚀 n 像素（0~8），保留图标外沿 n 像素原图、不铺星空；
- `.renderCutout('border')`：挖空——挖空图"有内容"（alpha > 0 且非纯黑）的像素处不渲染星空、保留原图标；
  参数可用**内置预设名**或 `命名空间:路径`；
- `.renderBaseOverlay('colorful_border')`：把叠加图按 alpha 合成进基础图标（layer0）——
  这是把图案补在底层图标上，**不是**盖在星空上方（位于星空之下、受 `.tint()` 影响）；参数同样支持**内置预设名**或 `命名空间:路径`；
- 上述操作可以组合（见文末示例）；未指定遮罩/预设时仍按图标轮廓自动生成。

```js
// 模板自带边框 + 内部星空
.template('hat').tint('#ffffff')
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderMaskPreset('inside')

// 自动遮罩内缩 1 像素（保留外沿）
.template('sword').tint('#ffffff')
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderInset(1)

// 预设内缩 + 用边框挖空（星空只在更靠内的区域）
.renderMaskPreset('inside').renderInset(2).renderCutout('border')

// 彩色边框合成进基础图标，星空在内部
.template('ingot').tint('#ffffff')
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderBaseOverlay('colorful_border')
.renderMaskPreset('inside')

// 自定义遮罩/挖空/叠加图
.renderMask('mypack:mask/item/my_stone_glow')
.renderCutout('mypack:mask/item/my_cutout')
.renderBaseOverlay('mypack:mask/item/my_frame')
```

**顶层覆盖 `.renderTopOverlay()`：把遮罩/边框真正盖在星空上方**

- `.renderTopOverlay(预设名或'命名空间:路径')`：在 Re-Avaritia 的模型渲染完基础图标与星空/光晕之后，再把该贴图画一层在最上面。
  **不透明像素会盖住星空和基础图标，透明像素透出下方内容**；它既不是 cosmic 的 mask，也不会合成进基础图标；
- 覆盖图按**原色**显示，**不受 `.tint()` 染色**；使用 cutout 绘制（alpha = 0 不画，其余按不透明绘制），建议贴图只使用 0/255 透明度；
- 参数支持内置预设名（尤其是 `colorful_border`、`colorful_inside` 等彩色版；灰度预设也可作为单色覆盖）或自定义 `命名空间:路径`；
- 自定义顶层覆盖贴图必须放在会被 blocks 图集拼接的目录：推荐
  `kubejs/assets/<命名空间>/textures/mask/...`，代码里写 `'<命名空间>:mask/...'`
  （Re-Avaritia 的图集配置会把所有命名空间的 `textures/mask/**` 拼进 blocks 图集）；
  仅存在于第三方资源包或放在未被拼接目录的图，运行时找不到 sprite 会告警一次并跳过；
- 可与 `.renderMaskPreset()` / `.renderInset()` / `.renderCutout()` 组合；也可以不配遮罩：
  此时默认遮罩是整颗图标轮廓，星空铺满图标，再由顶层覆盖把边框/图案盖住；
- 只在使用 Re-Avaritia 的渲染 loader 时生效，支持其 `cosmic`、`eternal`、`hell`、`unstable`、`cosmic_arc`、
  `halo`、`halo_cosmic`、`halo_eternal` 等模型；**未安装 Re-Avaritia** 时该 Mixin 会被跳过（不会报错、不会硬前置）；
  若 `renderLoader` 不是 `avaritia:*`，生成资产时会告警一次；
- 因为它是渲染完成后额外画的一层，不依赖基础图标的烘焙，所以**复合逐帧动画魂石也可以使用**；

```js
// 真正把彩色边框盖在星空上方（需安装 Re-Avaritia）
.template('colorful').tint('#ffffff')
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderTopOverlay('colorful_border')

// 自定义顶层覆盖（文件放在 kubejs/assets/mypack/textures/mask/item/my_frame.png）
.renderTopOverlay('mypack:mask/item/my_frame')
```

注意与限制：

- 无 `.renderMask` / `.renderMaskPreset` 时，遮罩默认仍按图标轮廓生成（旧行为不变）；
- 若用了 `#mask` 以外的配置但指定了遮罩选项，遮罩不会生效（客户端日志会告警一次）——配置里记得保留 `#mask`；
- `.renderBaseOverlay()` 只支持静态图标（模板或 `.icon()`）；复合逐帧动画魂石会告警并忽略叠加；
- `.tint()` 会同时作用于合成后的基础图标，所以彩色叠加素材请配 `.tint('#ffffff')`（或直接不改颜色）；
- 彩色预设若直接当掩码（不合成）时只有红通道有效，蓝/青区域星空会变淡/消失；请用灰度预设，或把彩色图用 `.renderBaseOverlay()` 合成进基础图标；
- `.renderTopOverlay()` 与 `.renderBaseOverlay()` 的区别：前者在星空**上方**、保留贴图原色、对静态/动画图标都有效；后者合成进 layer0 基础图标、在星空**下方**、受 `.tint()` 影响且只支持静态图标；
- `.renderTopOverlay()` 依赖 Re-Avaritia 1.4.5 的模型类/方法签名；客户端 Mixin 标记为可选（`require = 0`），若日后 Avaritia 版本变化导致方法不匹配，会跳过顶层覆盖而不会崩溃；若无法调用其 `bakeItem`，客户端会告警一次并停用顶层覆盖；
- loader 所属模组未安装时**自动回退为普通模型**并告警，不会崩溃、不会硬前置；
- 除宇宙星光外，还可以用 `avaritia:eternal`、`avaritia:hell`、`avaritia:unstable`、`avaritia:cosmic_arc`、`avaritia:halo`、`avaritia:halo_cosmic`、`avaritia:halo_eternal`
  等 Re-Avaritia 自带 loader，或其它模组注册的 loader；`.renderTopOverlay()` 对上述 Avaritia 模型同样生效；
- 渲染效果是**客户端**行为：模型与遮罩在客户端资源加载时生成，服务端只负责物品逻辑。

> Re-Avaritia 的 loader 配置示例（仅供参考，具体字段以对应模组为准）：
> `{"cosmic":{"mask":"#mask"}}`、`{"eternal":{"mask":"#mask"}}`、`{"hell":{"mask":"#mask"}}`、
> `{"unstable":{"mask":"#mask"}}`。

### 2.7 脚本内命名与描述

不想写语言文件时，可以直接在脚本里命名：

```js
.name('屠龙魂石')
.name('zh_cn', '屠龙魂石').name('en_us', 'Dragon Slayer')

.desc('手持龙息时攻击力 +10')
.desc('zh_cn', '第一行\n第二行').desc('en_us', 'Line one\nLine two')
```

- 设置了 `.name` / `.desc` 后，运行时直接覆盖显示名与描述，不再读取
  `item.<ns>.<path>` / `tooltip.<ns>.<path>.desc`；
- 客户端按当前语言取，服务端回退 `en_us` → 第一条；描述支持 `\n` 换行；
- 同时会自动生成 `assets/vis_kubejs_soulstone/lang/<语言>.json`（会合并本模组自带 lang，不覆盖其它文件），
  方便其它模组/资源包读取；
- 不写 `.name` / `.desc` 的魂石完全保持原来的语言文件行为。

---

## 3. 能力系统

### 3.1 触发器（trigger）

| 触发器 | 触发时机 | 目标 `ctx.target` | 伤害事件 |
|---|---|---|---|
| `attack` | 攻击命中（我的魂石 `InoHurtEvent` 攻击方） | 被攻击者 | ✅ |
| `hurt` | 自身受伤（`InoHurtEvent` 受击方） | 攻击者 | ✅ |
| `damage_final` | 护甲减免后的最终伤害 | 攻击者 | ✅ |
| `kill` | 击杀实体 | 死者 | ❌ |
| `death` | 自身死亡 | 击杀者 | ❌ |
| `respawn` | 重生 | — | ❌ |
| `tick` | 每 tick（非玩家实体为每秒） | — | ❌ |
| `second` | 每秒 | — | ❌ |
| `use` | 右键使用物品 | — | ❌ |
| `use_block` | 右键方块 | — | ❌ |
| `finish_use` | 使用物品完成（进食/拉弓） | — | ❌ |
| `break_block` | 破坏方块 | — | ❌ |
| `pickup` | 拾取物品 | — | ❌ |
| `drop` | 丢弃物品 | — | ❌ |
| `heal` | 被治疗 | — | ❌ |
| `critical` | 造成暴击 | 被攻击者 | ❌ |
| `exp` | 获得经验 | — | ❌ |
| `dimension` | 切换维度 | — | ❌ |
| `equip` | 装备魂石 | — | ❌ |
| `unequip` | 卸下魂石 | — | ❌ |
| `effect_added` | 获得/刷新药水效果（`MobEffectEvent.Added`） | — | ❌ |
| `effect_applicable` | 即将被施加药水效果（`MobEffectEvent.Applicable`，**可取消 = 免疫**） | — | ❌ |
| `effect_removed` | 药水效果结束：到期 / 被移除 / 死亡 | — | ❌ |
| `block_placed` | 放置方块（可取消 = 取消放置） | — | ❌ |
| `land` | 落地（`LivingFallEvent`，可取消 = 不掉血） | — | 仅倍率 |
| `projectile_hit` | 自己发射的投射物命中生物并造成伤害 | 被命中生物 | ✅ |
| `projectile_fired` | 自己发射出投射物 | — | ❌ |
| `shield_block` | 盾牌成功格挡（可取消 = 格挡失效） | 攻击者（若有） | ❌ |
| `level_up` | 玩家经验等级提升（每 20 tick 采样） | — | ❌ |
| `item_crafted` | 合成获得物品 | — | ❌ |
| `mount` | 骑上坐骑（可取消） | 坐骑（若是生物） | ❌ |
| `dismount` | 离开坐骑（可取消） | 坐骑（若是生物） | ❌ |
| `tame` | 驯服动物（可取消） | 被驯服的动物 | ❌ |
| `biome_change` | 所在生物群系变化（每 20 tick 采样） | — | ❌ |

**1.0.3 新触发器细则**（`event.getExtra()` 返回 `TriggerExtra` 载体，字段见 3.4 末尾）：

| 触发器 | `extra` 常用字段 | 说明 |
|---|---|---|
| `effect_added` | `effect, duration, amplifier, beneficial, source, oldDuration, oldAmplifier` | 不可取消；刷新同效果也会触发，旧值在 `old*` 里（之前没有该效果时为 -1） |
| `effect_applicable` | `effect, duration, amplifier, beneficial` | `ctx.cancel()` / `event.cancelEvent()` → 免疫；能力自己用 `effect/selfEffect` 施加的效果**不会**再回调（重入哨兵） |
| `effect_removed` | `effect, duration, amplifier, beneficial, reason` | `reason` = `expired` / `removed` / `death`（按到期事件、死亡状态与剩余时长推断）；同一 tick 的 Remove+Expired 只触发一次 |
| `block_placed` | `blockState, blockPos, entity` | `ctx.blockState()` / `ctx.blockId()` 与 `.block()/.blockTag()` 条件可用 |
| `land` | `distance, damageMultiplier` | `ctx.amount` = 下落距离；只有 `multiplyDamage(m)` 生效（改为落地伤害倍率），其它伤害动作无效 |
| `projectile_hit` | `entity`（投射物）, `living`（被命中者）, `entityType` | 来自 `InoHurtEvent`：有真实伤害，伤害乘区/吸血/取消都可用 |
| `projectile_fired` | `entity`（投射物）, `entityType` | 不可取消；`ctx.amount` = 初速度 |
| `shield_block` | `damage`（实际格挡量）, `originalDamage`（原始伤害） | `ctx.amount` = 格挡量，`ctx.target` = 攻击者；`ctx.cancel()` → 格挡失效 |
| `level_up` | `oldLevel, newLevel` | 采样类：最多约 1 秒延迟，只在升级时触发 |
| `item_crafted` | `item`（产物 ItemStack 副本） | `ctx.amount` = 产物数量；Shift 批量合成按次触发 |
| `mount` / `dismount` | `entity`（坐骑）, `entityType` | 同一个 `EntityMountEvent`；取消 = 阻止上/下坐骑 |
| `tame` | `entity`（动物）, `entityType` | 取消 = 驯服失败 |
| `biome_change` | `from, to` | 首次观测只建基线不触发；换维度/重生/登出会重置基线 |

- 未知的裸触发器名（不含冒号、也不在内置列表里）不再抛错：按魂石在启动日志告警一次并保留，这条能力永远不会触发；带 `:` 的第三方自定义触发器照常放行。

第三方模组可以通过 Java API 投递**自定义触发器**（`模组id:事件名`），脚本里用同一个 `.ability('其他mod:事件名', ...)` 引用。

### 3.2 条件（AbilityBuilder）

| 方法 | 含义 |
|---|---|
| `.chance(0~1)` | 概率；默认受幸运值修正，`.luck(false)` 关闭修正 |
| `.cooldown(秒)` | 内置冷却（每玩家/每能力） |
| `.limit(次数, 秒)` | 时间窗内最多触发几次 |
| `.healthAbove(0~1)` / `.healthBelow(0~1)` | 自身血量比例条件 |
| `.targetHealthAbove(0~1)` / `.targetHealthBelow(0~1)` | 目标血量比例条件 |
| `.targetType('minecraft:zombie', ...)` | 目标必须是这些实体类型之一 |
| `.targetTypeTag('minecraft:undead', ...)` | 目标实体类型必须带这些标签 |
| `.damageType('minecraft:magic', ...)` | 伤害类型必须是这些之一 |
| `.damageTypeTag('minecraft:is_projectile', ...)` | 伤害类型必须带这些标签 |
| `.requiresSelfEffect('minecraft:speed')` | 自身必须拥有该效果 |
| `.requiresTargetEffect('minecraft:slowness')` | 目标必须拥有该效果 |
| `.dimension('minecraft:the_nether')` | 维度条件 |
| `.maxLight(7)` / `.minY(60)` | 光照 / 高度条件 |
| `.dayTime(true)` | true=白天，false=夜晚 |
| `.sneaking(true)` / `.sprinting(true)` / `.onFire(true)` / `.inWater(true)` / `.flying(true)` | 状态条件 |
| `.mainhand('minecraft:stick')` / `.offhand(...)` | 手持物品条件 |
| `.block('minecraft:stone', ...)` | 触发方块必须是这些方块之一（`break_block` / `use_block`） |
| `.blockTag('minecraft:logs', ...)` | 触发方块必须带这些方块标签 |
| `.attributeAbove(id, 值)` / `.attributeBelow(id, 值)` | 自身属性条件 |
| `.hasItem(id, 数量)` / `.hasItemTag(tag)` | 背包/护甲/饰品物品条件 |
| `.hasStone(id)` | 必须已装备该魂石 |
| `.effectCountAtLeast(n)` | 药水效果数量下限 |
| `.condition(ctx => ctx.healthPercent() < 0.5)` | 自定义 JS 条件谓词 |
| `.priority(n)` | 1.0.3：同一触发器上的执行顺序，数值大者先执行（默认 0，相同保持声明顺序） |
| `.cooldownKey('x')` | 1.0.3：让这条能力的 `.cooldown()` 落到共享键 `k:x` 上，与 `ctx.setCooldown('x', 秒)` / `ctx.cooldownLeft('x')` 是同一个键（键长 ≤ 64） |
| `.radius(格)` | 1.0.3：范围类触发器半径，1~32（越界收敛并告警一次）；预留给 1.1.0 的 `entity_near`，当前版本不消费 |

### 3.3 动作（AbilityBuilder）

| 方法 | 含义 |
|---|---|
| `.damageAdd(值)` | 加算乘区：最终伤害 ×(1+值) |
| `.damageMultiply(倍率)` | 独立乘区：最终伤害 ×倍率 |
| `.fixedDamage(值)` | 固定伤害（先加后乘） |
| `.armorPenetration(百分比)` | 穿甲 |
| `.invulnTime(增量)` | 无敌帧倍率增量 |
| `.lifesteal(比例)` | 以最终伤害为基数吸血（攻击方） |
| `.heal(数值)` | 立即回复自身生命 |
| `.ignite(秒)` | 点燃目标 |
| `.effect('minecraft:slowness', 秒, 等级)` | 给目标施加效果（等级 0 = I 级） |
| `.selfEffect('minecraft:speed', 秒, 等级)` | 给自己施加效果 |
| `.knockback(强度)` | 击退目标 |
| `.giveExp(点数)` | 给自身经验 |
| `.giveItem('minecraft:diamond', 数量)` | 给自身物品（背包满时掉落在脚下） |
| `.setHealth(值)` | 把自身血量设为该值（不会触发死亡） |
| `.setTargetHealth(值)` | 把目标血量设为该值（不会触发死亡） |
| `.killSelf()` / `.killTarget()` | 走标准死亡流程（触发死亡事件、掉落、击杀统计） |
| `.damage(数值, 伤害类型)` | 对当前目标造成伤害（来源 = 佩戴者） |
| `.damageBypass(数值, 伤害类型)` | 同上，绕过无敌帧 |
| `.interval(tick)` | tick 触发器的检查间隔（默认 20） |
| `.command('指令')` | 以自身为执行者运行指令 |
| `.cancel()` | 取消本次事件：伤害类触发器 = 取消伤害；`effect_applicable` = 免疫；`block_placed` / `land` / `mount` / `dismount` / `shield_block` / `tame` / `projectile_hit` = 拦截对应事件；其它触发器为 no-op |
| `.run(ctx => { ... })` | 内联 JS，在条件/动作之后执行 |

> 伤害类动作只在带伤害事件的触发器（`attack`/`hurt`/`damage_final`，以及 1.0.3 的 `projectile_hit`）上生效；
> `land` 上只有 `multiplyDamage` 生效（落地伤害倍率）；其它触发器上只记录数值，不会造成伤害。需要主动伤害请用 `ctx.damage(...)` 或 `ctx.command('damage ...')`。

### 3.4 内联 JS 的 `ctx` 对象

`ctx` 是 `AbilityContext`，常用方法：

**查询**

| 方法 | 说明 |
|---|---|
| `ctx.wearer` / `ctx.getWearer()` | 佩戴者 |
| `ctx.target` / `ctx.getTarget()` | 目标（可能为 null） |
| `ctx.getLevel()` | 世界 |
| `ctx.getAmount()` | 触发时的伤害数值 |
| `ctx.healthPercent()` / `ctx.targetHealthPercent()` | 血量比例 |
| `ctx.isAttacking()` / `ctx.isHurt()` | 攻击方 / 受击方 |
| `ctx.sourceType()` | 伤害类型 id |
| `ctx.isDamageType('minecraft:magic')` | 伤害类型判断 |
| `ctx.targetIs('minecraft:zombie')` | 目标类型判断 |
| `ctx.mainhand()` / `ctx.offhand()` | 手持物品 |
| `ctx.blockId()` / `ctx.blockState()` | 触发方块 id / BlockState（`break_block`、`use_block`） |
| `ctx.luck()` | 幸运值 |
| `ctx.persistentInt('键')` / `ctx.setPersistentInt('键', 值)` | 实体持久数据 |

**随机 / 冷却**

| 方法 | 说明 |
|---|---|
| `ctx.chance(0.1)` | 概率（不含幸运） |
| `ctx.chanceLucky(0.1)` | 概率（含幸运修正） |
| `ctx.randomDouble()` / `ctx.randomInt(n)` | 随机数 |
| `ctx.cooledDown()` | 当前能力是否冷却完毕 |

**伤害与效果**

| 方法 | 说明 |
|---|---|
| `ctx.addDamage(v)` / `ctx.multiplyDamage(m)` / `ctx.fixedDamage(v)` | 三个乘区 |
| `ctx.armorPenetration(p)` / `ctx.invulnTime(v)` / `ctx.lifesteal(r)` | 穿甲 / 无敌帧 / 吸血 |
| `ctx.cancel()` | 取消伤害 |
| `ctx.heal(v)` / `ctx.ignite(秒)` | 回复 / 点燃 |
| `ctx.effect('id', 秒, 等级)` / `ctx.selfEffect(...)` / `ctx.removeEffect('id')` | 效果 |
| `ctx.knockback(强度)` / `ctx.giveExp(n)` / `ctx.command('指令')` | 击退 / 经验 / 指令 |
| `ctx.giveItem('id', 数量)` | 给佩戴者物品 |
| `ctx.setHealth(值)` / `ctx.setTargetHealth(值)` | 设置血量（不会触发死亡） |
| `ctx.killSelf()` / `ctx.killTarget()` | 标准死亡流程 |
| `ctx.damage(target, 数值, '伤害类型')` | 主动伤害，来源 = 佩戴者 |
| `ctx.damage(target, 数值, 类型, null)` | 无来源伤害 |
| `ctx.damageBypass(...)` / `ctx.damageFormulaBypass(...)` | 绕过无敌帧 |
| `ctx.damageFormula(target, (ctx, target) => 数值, 类型)` | 公式伤害 |

**属性 / 物品 / 空间 / 便利查询**

| 方法 | 说明 |
|---|---|
| `ctx.attribute('id')` / `ctx.attributeBase('id')` | 自身属性总值 / 基础值 |
| `ctx.attributeOf(entity, 'id')` / `ctx.attributeBaseOf(...)` | 任意实体的属性 |
| `ctx.hasAttribute('id')` | 该实体是否有此属性 |
| `ctx.inventory()` / `ctx.inventoryAll()` | 主背包 / 全部物品 |
| `ctx.armor('head')` / `ctx.armorItems()` | 护甲 |
| `ctx.curios()` / `ctx.curios('soul_stone')` | 饰品（无 Curios 为空） |
| `ctx.countItem('id')` / `ctx.countItemTag('tag')` | 物品计数 |
| `ctx.hasItem(...)` / `ctx.hasItemTag(...)` / `ctx.mainhandTag(...)` / `ctx.offhandTag(...)` | 物品判断 |
| `ctx.itemHasTag(stack, 'tag')` / `ctx.entityHasTag(entity, 'tag')` | 物品 / 实体类型标签 |
| `ctx.activeStones()` / `ctx.stoneCount()` / `ctx.hasStone('id')` | 当前生效魂石 |
| `ctx.effectCount()` / `ctx.hasEffect('id')` / `ctx.effectAmplifier('id')` / `ctx.effectDuration('id')` | 药水效果 |
| `ctx.inSight(半径)` / `ctx.outOfSight(半径)` | 视线内 / 视线外（raycast） |
| `ctx.inSightWhere(...)` / `ctx.outOfSightWhere(...)` | 带谓词的视线筛选 |
| `ctx.cone(半径, 总角度)` / `ctx.cone(半径, 总角度, true)` | 锥形（true = 忽略俯仰） |
| `ctx.coneWhere(半径, 角度, 谓词)` / `ctx.coneWhere(半径, 角度, true, 谓词)` | 带谓词锥形 |
| `ctx.canSee(entity)` / `ctx.distanceTo(entity)` | 单目标视线 / 距离 |
| `ctx.health()` / `ctx.maxHealth()` / `ctx.absorption()` / `ctx.armorValue()` / `ctx.toughness()` / `ctx.isDead()` | 生命 / 防御 |
| `ctx.foodLevel()` / `ctx.saturation()` / `ctx.xpLevel()` / `ctx.xpTotal()` / `ctx.xpProgress()` | 饥饿 / 经验 |
| `ctx.dimensionId()` / `ctx.biomeId()` / `ctx.lightLevel()` / `ctx.y()` | 世界信息 |
| `ctx.isDay()` / `ctx.isNight()` / `ctx.isRaining()` / `ctx.isThundering()` | 天气 / 时间 |
| `ctx.targetHealth()` / `ctx.targetMaxHealth()` / `ctx.targetArmorValue()` | 目标数值 |
| `ctx.isSneaking()` / `ctx.isSprinting()` / `ctx.isOnFire()` / `ctx.isInWater()` / `ctx.isFlying()` | 状态 |
| `ctx.isAllied(entity)` / `ctx.teamName()` | 队伍关系 |
| `ctx.persistentDouble/String/Boolean(k)` + `setPersistentXxx` | 持久数据 |

**1.0.3 新增：效果 / 标签 / 冷却 / 开关 / 反馈 / 射线 / 调度**

| 方法 | 说明 |
|---|---|
| `ctx.effects()` | 佩戴者全部效果，JS 原生数组 `[{id, duration, amplifier, beneficial}]` |
| `ctx.effectInfo('id')` | 单个效果详情 `{id, duration, amplifier, beneficial}`；没有该效果返回 `null` |
| `ctx.setEffectDuration('id', ticks)` | 只改剩余时长（tick，`-1` = 无限），成功返回 `true`；不动等级/粒子等其它属性，不触发 Added/Remove/Applicable，改完自动补发原版效果更新包让客户端图标同步 |
| `ctx.targetHasTag('tag')` | 当前目标是否带该实体类型标签（允许写 `#` 前缀；无目标为 `false`） |
| `ctx.itemHasTag('tag')` | 当前触发物品（`extra`）是否带该物品标签；1 参重载，2 参 `ctx.itemHasTag(stack, tag)` 仍然可用 |
| `ctx.toggled()` / `ctx.setToggled(true/false)` | 每实体 × 每能力的持久开关（存实体 NBT `vis_kubejs_soulstone:toggle:<魂石>#<序号>`，默认 `false`） |
| `ctx.cooldownLeft('x')` | 自定义冷却键 `x` 剩余秒数（就绪返回 0） |
| `ctx.setCooldown('x', 秒)` | 设置自定义冷却键；`<= 0` 清除。键空间 `k:x`，与 `.cooldownKey('x')` 互通，键长 ≤ 64 |
| `ctx.message('文本')` / `ctx.message('文本', true)` | 给佩戴者（`ServerPlayer`）发消息；`true` 走物品栏上方，文本截断 256 字符 |
| `ctx.sound('id', 音量, 音高)` | 只发给佩戴者本人；音量 0~4、音高 0.5~2；id 不存在告警一次 |
| `ctx.particle('id', 数量, 扩散)` | 只发给佩戴者本人；仅无参数粒子（`SimpleParticleType`，如 `minecraft:flame`、`minecraft:heart`），需要参数的（`dust`/`block` 等）告警一次并跳过；数量 0~256、扩散 0~16 格 |
| `ctx.raycast(格)` / `ctx.raycast(格, true)` | 从眼睛沿视线发射射线（0~64 格），返回 `{entity, block, blockId, hitPos, distance}` 或 `null`；默认先算方块碰撞再找实体、谁近取谁；`true` 忽略方块只看实体 |
| `ctx.schedule(延迟tick, fn)` | 延迟后在服务器主线程的 tick 末尾执行一次 `fn(ctx)`；`<= 0` 视为下一 tick |
| `ctx.repeat(次数, 间隔tick, fn)` | 每 `间隔` tick 执行一次，共 `次数` 次（`<= 0` 为无限），返回带 `cancel()` 的句柄；`fn` 抛异常会记录并终止该循环 |
| `ctx.cancel()` | 在可取消的触发器上生效（见 3.3 `.cancel()`） |

- 调度回调收到的是能力上下文的快照（`stoneId/abilityIndex/trigger` 保留）；被捕获的 `target` 若已死亡/移除/换维度会被置 `null`；回调**不重走**条件/冷却/概率，也不重投 `SoulStoneEvents`。
- 每个实体最多 64 个挂起任务，超了告警一次并拒绝；任务不持久化，实体死亡/移除/登出/换维度、停服、数据包重载（`/reload`）都会清理。
- 新触发器的 `event.getExtra()` 是一个 `TriggerExtra`，公开字段：`entity, living, item, blockState, blockPos, effect, duration, amplifier, beneficial, source, oldDuration, oldAmplifier, reason, instance, entityType, distance, damageMultiplier, damage, originalDamage, oldLevel, newLevel, from, to`（按触发器取用，未用到的保持默认值）。

**附近实体与范围属性**

| 方法 | 说明 |
|---|---|
| `ctx.nearby(半径)` | 半径内所有存活生物（不含自己，半径上限 64） |
| `ctx.nearbyMonsters(半径)` | 怪物（`Enemy`） |
| `ctx.nearbyAnimals(半径)` | 动物（`Animal`） |
| `ctx.nearbyMinions(半径)` | 佩戴者的仆从（主人是佩戴者的 `OwnableEntity` / 已驯服生物） |
| `ctx.nearbyAllies(半径)` | 仆从 + 同队 + 自己驯服的生物 |
| `ctx.nearbyPlayers(半径)` | 玩家 |
| `ctx.nearbyWhere(半径, 实体 => 条件)` | 自定义筛选 |
| `ctx.isMinion(实体)` | 该实体是否是佩戴者的仆从 |
| `ctx.modifyAttribute(实体, '属性id', 数值, 运算, 秒数)` | 给目标施加/刷新临时属性修饰符 |
| `ctx.modifySelfAttribute('属性id', 数值, 运算, 秒数)` | 给自己施加/刷新临时属性修饰符 |

示例（写进 `.run(ctx => { ... })` 或 `SoulStoneEvents`）：

```js
// 16 格内所有怪物移动速度 -100%
ctx.nearbyMonsters(16).forEach(mob =>
  ctx.modifyAttribute(mob, 'minecraft:generic.movement_speed', -1, 'multiply_total', 2))

// 16 格内所有仆从攻击力 +100%
ctx.nearbyMinions(16).forEach(minion =>
  ctx.modifyAttribute(minion, 'minecraft:generic.attack_damage', 1, 'multiply_total', 2))
```

- 同一「魂石 + 能力 + 目标 + 属性」共用一个 UUID：重复施加只刷新时长与数值，**不会叠加**；
- 到期由服务端自动移除；实体死亡/卸载也会自然清理；
- 属性 id 写错或对应模组未安装时只告警一次并跳过，不会崩溃；
- 属性修饰符在服务端生效（移动速度、攻击力等 AI/结算均为服务端权威），客户端面板不保证实时同步。

> 1.20.1 没有通用的"跳跃高度"属性（只有马的 `minecraft:horse.jump_strength`），
> 减速类效果请用 `minecraft:generic.movement_speed`；想做跳跃压制可以用 `ctx.command` 或自定义模组事件。

### 3.5 冷却与限次

- 冷却键 = `魂石 id + 能力序号`，每个玩家（实体）独立，存放在实体持久数据里；
- `.cooldown(秒)` 与 `ctx.cooledDown()` 使用同一个冷却；
- 判定顺序：静态条件 → 冷却是否就绪 → 概率 → 限次 → 消耗冷却 → 执行动作 → 执行内联 JS；
- `tick` 触发器默认 **20 tick 检查一次**，可用 `.interval(tick)` 覆盖，或用魂石级
  `.tickInterval(tick)` 设置默认值；不同能力会按序号做相位分散，避免同一 tick 扎堆；
- 非玩家实体（女仆等）的 `tick` 仍按每秒采样一次，因此实际间隔是"20 tick 的整数倍"。
- 概率没通过时不会消耗冷却与限次；
- 1.0.3：`.cooldownKey('x')` 可把冷却记到共享键 `k:x` 上（自定义键存在实体 NBT `vis_kubejs_soulstone:cd:k:<x>`，跨重登保留），与 `ctx.cooldownLeft/setCooldown` 是同一个键；限次窗口仍按能力自身计数，不受共享键影响。

---

## 4. 复合魂石

```js
event.create('vis_soulstone:miner_soul_stone', 'soul_stone')
  .inherit('mine_fargo:coal_soul_stone', 'mine_fargo:iron_soul_stone')
  .recipe()
```

### 4.1 规则

- `.inherit(...)` 可以传多个 id、数组或任意 Iterable；
- 可以继承：任意普通魂石、任意复合魂石、我的魂石的聚合魂石（如 `mine_fargo:soul_of_ores`）；
- **不可以**继承：`mine_fargo:chest_soul_stone`、`mine_fargo:ender_chest_soul_stone`、`mine_fargo:soul_of_inolia`、自己；
- 继承链会递归展开并去重，形成环会报错并跳过该分支；
- 复合魂石**不能**再声明 `attribute` / `ability`，写了会被忽略并打警告（能力完全来自继承）；
- 彩蛋相关的继承限制见 [2.5](#25-彩蛋魂石可选)：非彩蛋复合魂石不能继承彩蛋魂石，彩蛋复合魂石只能继承彩蛋魂石。
- 1.0.3：`.hidden()` 让魂石不出现在创意标签页（仍注册、可 `/give`、仍参与继承/互斥/彩蛋规则）。
- 1.0.3：`.inheritFilter('attribute', 'ability', 'description')` 白名单（默认三者全选；不传参数 = 都不继承；未知维度启动即抛错）。
- 1.0.3：`.inheritExcept(...)` 黑名单，三种写法可混用：`'description'`（不要描述）、`'ns:xxx_soul_stone'`（整枚叶子不要：能力与属性都不继承）、`'ns:xxx_soul_stone#2'`（只排除该叶子的第 2 条能力，序号从 0 起、按该叶子的 `.ability()` 声明顺序）。先 filter 后 except；只作用于能力收集、属性计算与描述拼接，`components()` 保持未过滤（互斥、默认材质、自动配方不受影响）。

```js
event.create('vis_soulstone:quiet_soul_stone', 'soul_stone')
  .inherit('vis_soulstone:a_soul_stone', 'vis_soulstone:b_soul_stone')
  .inheritExcept('description', 'vis_soulstone:b_soul_stone#0') // 不要 a/b 的描述，也不要 b 的第 1 条能力
  .recipe()
```

### 4.2 继承的语义

| 项目 | 行为 |
|---|---|
| 属性 | 组成魂石自身属性的并集；我的魂石的魂石直接取它自己的属性计算（随它配置实时变化） |
| 能力 | 组成魂石的全部能力（含内联 JS）；我的魂石原生能力也会被继承（见 4.5） |
| 描述 | 自动拼接每个组成魂石的描述（我的魂石取它自己解析好的描述行） |
| 开关 | 复合魂石整体一个开关；每个组成魂石自己的开关也仍然生效 |
| 伊始之魂 | 自动继承复合魂石（等同继承它的全部组成魂石） |
| 箱子/末影箱 | 可以放入；放入后按组成魂石生效 |
| **互斥** | 同一份组成魂石不能同时通过"叶子"和"复合魂石"生效：装备时双向拦截（叶子↔含它的复合、共享叶子的两个复合、同种重复），避免属性重复计算 |

### 4.3 自动配方

`.recipe()` 生成 `无序合成`：

- 材料 = **直接继承的魂石**（不是展开后的叶子）；
- 继承数 > 9 时不生成（工作台放不下），并打警告；
- 配方 id = `vis_kubejs_soulstone:generated/<命名空间>/<路径>_crafting`；
- 启动时自动写入 `kubejs/data/vis_kubejs_soulstone/recipes/generated/`（每次启动先清空重建，避免残留），
  由原版数据包加载器读取，**不依赖 `ServerEvents.recipes` 是否有监听者**；
- 如果整合包里恰好有 `ServerEvents.recipes` 监听，同一 id 还会在运行期再注入一次，二者不会重复；
- 改动魂石脚本后需要重启游戏/服务器，配方才会重新生成。

**自定义有序配方（1.0.3）**：`.recipe('shaped', pattern, keys)` 生成 `minecraft:crafting_shaped`，并覆盖该魂石的自动无序配方：

```js
.recipe('shaped', [
  'ABA',
  'CDC'
], {
  A: 'minecraft:stone',
  B: '#minecraft:planks',   // # 开头 = 物品标签
  C: 'minecraft:diamond',
  D: 'minecraft:stick'
})
```

- `pattern` 为 1~3 行、每行 1~3 个字符且等宽，空格表示留空；
- `keys` 的键是单个字符，值为物品 id 或 `#标签`；pattern 里用到的字符必须在 keys 里定义；
- 格式不合法（行数/宽度/未定义字符/id 非法）在启动脚本阶段立即抛出带说明的错误；
- 配方 id 与无序配方相同（`vis_kubejs_soulstone:generated/<命名空间>/<路径>_crafting`），同样写入 `kubejs/data/.../generated/` 并支持运行期注入。

### 4.4 默认材质：逐帧切换继承魂石的材质

不写 `.template(...)` 也不写 `.icon(...)` 时：

- 客户端资源重载时，按继承顺序把每个组成魂石的图标（模板染色 / 自定义纹理 / 我的魂石贴图）竖向拼成 spritesheet；
- 生成 `<命名空间>:textures/item/<路径>.png` 与 `.png.mcmeta`，逐帧循环；
- 每帧时长 `.frameTime(tick)`，默认 **20 tick（1 秒）**；
- 1.0.3：默认在帧之间做**交叉淡化插值**（`.mcmeta` 写入 `"interpolate": true`，`.frameInterpolate(false)` 可回退为原来的硬切）；`interpolate` 与 `frametime` 是乘法关系——过渡总时长仍是 `frametime`，想让切换更利落可配 `.frameTime(10)` 左右（2~3 帧建议 10~14，≥4 帧建议 8~10）；
- 旧 `.mcmeta` 会被同名覆盖，不需要手工删除；材质/`.mcmeta` 在启动（资源生成）期写入，改脚本后需重启；
- 找不到某个组成魂石的贴图时会跳过该帧；全部找不到时用 `none` 模板兜底并打警告。

### 4.5 与「我的魂石」原生能力的兼容

本模组对「我的魂石」做了 3 处最小注入（最低兼容 `1.4.3`；注入是**可选**的：我的魂石后续版本若改动了这些方法，只会在启动日志告警、不会崩溃，等本模组后续版本再适配）：

1. `SoulAttributeHandler.components(Item)`：把复合魂石展开成组成魂石；伊始之魂的组成物里剔除我们的复合魂石，避免属性重复计算；
2. `SoulAttributeHandler.isAggregate(Item)`：复合魂石按聚合魂石处理；
3. `MyGoUtil.getCuriosItems(LivingEntity)`：把组成魂石补进 curios 集合，让我的魂石中央 `HurtEvent`/`TickEvent` 里 `hasXxx(...)` 判断也认复合魂石。

因此复合魂石可以完整继承我的魂石原生魂石的能力（包括写死在中央事件里的那部分）。

---

## 5. 服务端事件 SoulStoneEvents

`kubejs/server_scripts/soul_stones.js`：

```js
SoulStoneEvents.attack(event => {
  if (!event.has('vis_soulstone:visitor0_soul_stone')) return
  event.addDamage(1)
})
```

- 每个触发时机**只投递一次**；
- `event.has(id)` 判断某魂石是否生效：继承链会展开，我的魂石原生魂石也算；
- 只要玩家身上有任意生效魂石，事件就会触发（所以也能监听我的魂石原生魂石）；
- 没有监听者时几乎零开销，适合写复杂/跨魂石逻辑，`/reload` 可热重载。

### 5.1 事件列表

`attack`、`hurt`、`damage_final`、`kill`、`death`、`respawn`、`tick`、`second`、`use`、`use_block`、`finish_use`、`break_block`、`pickup`、`drop`、`heal`、`critical`、`exp`、`dimension`、`equip`、`unequip`。

1.0.3 新增（共 34 个）：`effect_added`、`effect_applicable`、`effect_removed`、`block_placed`、`land`、`projectile_hit`、`projectile_fired`、`shield_block`、`level_up`、`item_crafted`、`mount`、`dismount`、`tame`、`biome_change`。

### 5.2 事件对象

| 成员 | 说明 |
|---|---|
| `event.player` | 佩戴者 |
| `event.trigger` | 触发器名 |
| `event.stones` | 当前生效的魂石 id 列表 |
| `event.has('id')` / `event.hasAny()` | 魂石是否生效 |
| `event.getTarget()` | 目标 |
| `event.getAmount()` | 伤害数值 |
| `event.getExtra()` | 触发器附加数据（物品/方块状态/经验球等） |
| `event.addDamage/multiplyDamage/fixedDamage/armorPenetration/invulnTime/lifesteal` | 伤害乘区 |
| `event.cancelDamage()` | 取消伤害（注意不是 `cancel()`） |
| `event.heal/ignite/effect/selfEffect/removeEffect/knockback/giveExp/command` | 效果与指令 |
| `event.healthPercent()/targetHealthPercent()/luck()/isAttacking()/sourceType()` | 查询 |
| `event.chance(p)/chanceLucky(p)` | 概率 |
| `event.random()` | 0~1 随机数 |
| `event.persistentInt(k)` / `event.setPersistentInt(k,v)` | 持久数据 |
| `event.cancelEvent()` | 1.0.3：取消本次可取消事件（`cancel()` 被 KubeJS `EventJS` 占用，不要用） |
| `event.targetHasTag(tag)` / `event.itemHasTag(tag)` | 1.0.3：目标实体标签 / 当前触发物品标签 |
| `event.effects()` / `event.effectInfo(id)` / `event.setEffectDuration(id, ticks)` | 1.0.3：效果列表 / 单个效果 / 改剩余时长（同 `ctx`） |
| `event.cooldownLeft(id)` / `event.setCooldown(id, sec)` / `event.toggled()` / `event.setToggled(b)` | 1.0.3：共享冷却键 / 能力开关（同 `ctx`） |
| `event.message/ sound/ particle/ raycast/ schedule/ repeat` | 1.0.3：与 `ctx` 同名方法完全一致 |

完整示例：

```js
SoulStoneEvents.kill(event => {
  if (!event.has('vis_soulstone:miner_soul_stone')) return
  const victim = event.getTarget()
  if (victim && victim.isMonster()) {
    event.giveExp(5)
    event.selfEffect('minecraft:haste', 10, 0)
  }
})
```

---

## 6. Java API（给其它模组）

包名：`com.inolia_zaicek.vis_kubejs_soulstone.api.SoulStoneAPI`

```java
import com.inolia_zaicek.vis_kubejs_soulstone.api.SoulStoneAPI;
import com.inolia_zaicek.vis_kubejs_soulstone.ability.AbilityContext;

// 查询玩家当前生效的魂石（含继承展开）
List<ResourceLocation> stones = SoulStoneAPI.activeStones(player);
boolean hasIron = SoulStoneAPI.isActive(player, new ResourceLocation("mine_fargo", "iron_soul_stone"));

// 投递自定义事件：整合包作者即可用 .ability('mymod:dodge', ctx => ...) 响应
AbilityContext ctx = SoulStoneAPI.newContext(player, "mymod:dodge", false);
ctx.amount = 5;
SoulStoneAPI.fire(ctx);
```

| 方法 | 说明 |
|---|---|
| `activeStones(LivingEntity)` | 生效魂石 id 列表 |
| `isActive(LivingEntity, ResourceLocation)` | 某魂石是否生效 |
| `definition(ResourceLocation)` / `definitions()` | 查询 KubeJS 魂石定义 |
| `isKubeJSStone(ResourceLocation)` | 是否由本模组注册 |
| `newContext(...)` | 创建能力上下文 |
| `fire(AbilityContext)` | 派发能力 + KubeJS 事件 |
| `fireTrigger(String, LivingEntity)` | 按触发器 id 直接派发 |

---

## 7. 与「我的魂石」的兼容

| 功能 | 行为 |
|---|---|
| **伊始之魂** | 自动继承所有 KJS 魂石（属性 + 能力 + 描述） |
| **箱子魂石 / 末影箱魂石** | 可以放入；放入后按灵魂石开关与组成魂石生效 |
| **局内开关** | Alt+K 打开魂石设置；每个 KJS 魂石自动出现在它所属命名空间的分组里，可分别开关「能力」与「属性」 |
| **魂石栏（Curios）** | 检测到 Curios 时，所有 KJS 魂石自动实现 `ICurioItem`，并自动写入 `curios:soul_stone` 物品标签，可直接装备到魂石栏——**不需要手动加标签、不需要脚本、不需要任何额外设置**；没有 Curios 时模组仍可加载，只是无法装备到饰品栏 |
| **提示置灰** | 能力被关闭后，描述行自动变成深灰色并追加提示 |

> **关于"不硬前置 Curios"**：本模组不把 Curios 声明为硬前置、代码层也不强制加载它。
> 它完全不是说"KJS 魂石不能进饰品栏"——恰恰相反，只要环境里有 Curios，
> 每个自定义魂石都会自动获得饰品能力并可装备到魂石栏。
> （注意：我的魂石 1.4.3 自身仍依赖 Curios，所以实际整合包里 Curios 总是存在。）
>
> Curios 5.x 的槽位校验（`CuriosImplMixinHooks#isStackValid`）是**按物品标签**判定的：
> 物品必须出现在 `curios:<槽位名>` 或 `curios:curio` 标签里，只实现 `ICurioItem` 并不够。
> 因此本模组启动时会自动生成/合并 `kubejs/data/curios/tags/items/soul_stone.json`，
> 把当前所有 KJS 魂石写进去（`required: false`、`replace: false`，与我的魂石 jar 内的同名标签合并），
> 效果与原生魂石一致：**只能装备在魂石栏**，不会占用戒指/项链等其它槽位。
> 增删魂石后需要重启，让标签重新生成。

> 魂石设置界面按**命名空间**分组（因为 KJS 物品不是独立 mod），建议同一整合包的所有魂石使用统一命名空间，例如全部用 `vis_soulstone:`。

---

## 8. 语言键与本地化

| 用途 | 格式 | 示例 |
|---|---|---|
| 物品名 | `item.<命名空间>.<路径>` | `item.vis_soulstone.visitor0_soul_stone` |
| 能力描述 | `tooltip.<命名空间>.<路径>.desc` | `tooltip.vis_soulstone.visitor0_soul_stone.desc` |

- 描述支持 `\n` 换行；
- 复合魂石不需要写描述键：会自动拼接组成魂石的描述；
- 语言文件放在 `kubejs/assets/<命名空间>/lang/zh_cn.json`；
- 模组自带 `zh_cn` / `en_us` 只包含标签页名与"能力已关闭"提示。
- 也可以完全不写语言文件：用 `.name(...)` / `.desc(...)` 在脚本内命名（见 2.7），
  同时会自动生成 `assets/vis_kubejs_soulstone/lang/<语言>.json`。

---

## 9. 已知限制

1. **伊始之魂的原生重复计算**：我的魂石对「聚合魂石 + 其叶子」会各算一次属性（既有行为）。我们只从伊始之魂的组成物里剔除**我们的复合魂石**与**彩蛋魂石**，不改变它原有逻辑。
2. **范围属性的客户端同步**：`ctx.modifyAttribute` 施加的是服务端临时修饰符，移动速度、攻击力等结算均在服务端生效；客户端属性面板不保证实时刷新（不影响实际效果）。
3. **动态/条件属性的刷新延迟**：按 `attributeInterval`（默认 20 tick）重算，最多有约 1 秒延迟；只在服务端生效，工具提示不显示动态数值。
4. **没有通用"跳跃高度"属性**：1.20.1 只有马的 `minecraft:horse.jump_strength`，想压制跳跃请用 `movement_speed`、`ctx.command` 或自定义模组事件。
5. **`damageBypass` 只绕过无敌帧**：生物自身的伤害免疫（如火焰免疫）仍然生效。
6. **自定义纹理的动画帧**：如果组成魂石的贴图既不在 `kubejs/assets` 也不在对应模组 jar 里（例如只存在于第三方资源包），运行时会读不到，该帧被跳过。
7. **tick 触发器**：默认 20 tick 检查一次（`.interval()` / `.tickInterval()` 可调）；非玩家实体（女仆等）按每秒采样，实际间隔是 20 tick 的整数倍。
8. **复合魂石的能力/属性声明**会被忽略（只继承组成魂石）。
9. **内联 JS 能力在服务端执行**，只有服务端可见的效果；客户端表现请用 `command`（粒子/音效）等方式。
10. **Curios**：本模组不硬性前置 Curios，代码层按"检测到才启用"处理——没有 Curios 时可正常加载（只是魂石不能装备到饰品栏）；有 Curios 时所有 KJS 魂石自动可装备到魂石栏，无需任何配置。我的魂石 1.4.3 自身仍依赖 Curios，因此实际整合包中 Curios 总是存在。
11. **`entity_near` 触发器与 `.tooltip(ctx => String)` 动态描述行尚未实装**，留待 1.1.0；`.radius(...)` 在 1.0.3 只登记不生效。
12. **`level_up` / `biome_change` 是采样触发器**：挂在玩家每秒一次的 SECOND 分支（每 20 tick 一次），事件最多有约 1 秒延迟；首次观测只建基线不触发，换维度/重生/登出会重置基线。
13. **`effect_removed` 的 `reason` 是推断值**：命中 `Expired` 为 `expired`；仅命中 `Remove` 时按「实体正在死亡 → `death`」「剩余时长 ≤ 0 → `expired`」「其它 → `removed`」判断；同一 tick 的 Remove+Expired 只触发一次。
14. **`effect_applicable` 重入哨兵**：引擎用 `effect()/selfEffect()` 施加效果时不回调 `effect_applicable`/`effect_added`/`effect_removed`；脚本里直接调用 `ctx.selfEffect` 再叠加监听同一触发器不会造成死循环。
15. **调度任务不持久化**：`ctx.schedule/repeat` 的挂起任务在停服、重登、`/reload`（数据包重载）时清空，不写 NBT；每实体同时最多 64 个。
16. **客户端反馈只对玩家生效**：`ctx.message/sound/particle` 只发给 `ServerPlayer` 本人，非玩家佩戴者调用为 no-op；`particle` 仅支持无参数粒子。
17. **`inheritFilter('attribute')` 的边界**：属性被过滤掉的叶子仍会出现在 `ctx.activeStones()` / `event.has()` 中（它可能仍提供能力或描述），只是不参与属性计算与动态属性刷新。

---

## 10. 常见错误

| 报错 / 日志 | 原因 / 解决 |
|---|---|
| `魂石 id 必须以 _soul_stone 结尾` | 改 id，例如 `visitor0_soul_stone` |
| `模板 'xxx' 未被自动扫描到，将按约定路径 ... 解析` | 只是告警：把 PNG 放进 `kubejs/assets/<ns>/textures/...` 即可，资源包模板可忽略 |
| `属性 xxx 不存在（对应模组未安装或 id 写错），该条属性已跳过` | 运行期告警，不中断启动；修正属性 id 或安装对应模组 |
| `未知的属性运算方式` | 只能用 `addition` / `multiply_base` / `multiply_total` |
| `魂石 ... 继承的 ... 不存在` | 启动日志里的错误，检查被继承魂石 id 或前置模组 |
| `不能继承 mine_fargo:chest_soul_stone` | 箱子/末影箱/伊始之魂不可被继承 |
| `复合魂石 ... 上声明的 attribute 会被忽略` | 复合魂石不写 `attribute`/`ability` |
| 能力不触发 | 检查 `SoulSettings` 里的开关、冷却、概率条件；`/kubejs reload server_scripts` 后重试 |
| `彩蛋魂石规则校验失败，魂石 ... 不会被注册：...` | 彩蛋继承魂石只能继承彩蛋魂石；非彩蛋复合魂石不能继承彩蛋魂石；按日志给出的原因修改，其它魂石不受影响 |
| 魂石无法装备到魂石栏 | 1.0.3+ 会在启动时自动把 KJS 魂石写入 `kubejs/data/curios/tags/items/soul_stone.json`；确认该文件包含你的魂石 id，增删魂石后需要**重启**（不是 `/reload`） |
| 材质是紫黑格 | 模板名对应的贴图不存在、`icon` 路径不存在，或资源包未重载（F3+T） |
| `使用了未知触发器 'xxx'（不在内置列表且没有命名空间）` | 1.0.3 起只是告警：该能力永远不会触发；检查拼写，或写成 `模组id:事件名` 的第三方触发器 |
| `未知的 inheritFilter 维度 'xxx'` | 只能用 `attribute` / `ability` / `description` |
| `inheritExcept 只能排除 'description'、'命名空间:魂石id' 或 '命名空间:魂石id#能力序号'` | 按提示改写；能力序号从 0 起，是该叶子 `.ability()` 的声明顺序 |
| `recipe('shaped', ...) 每行必须等宽 / 用到了字符 'X'，但 keys 里没有定义` | 修正 pattern 或 keys；行数 1~3、每行 1~3 字符、空格留空 |
| `cooldownKey 最长 64 个字符` | 缩短共享冷却键 |
| `修改效果时长失败` / `setEffectDuration` 返回 false | 确认效果 id 正确且佩戴者身上确实有该效果、`ticks >= -1`；若日志报 Mixin 注入失败，检查 `MobEffectInstanceAccessor` 是否被其它模组冲突 |

---

## 11. 文件结构

```
kubejs/
├─ startup_scripts/
│  └─ soul_stones.js          # 魂石定义
├─ server_scripts/
│  └─ soul_stones_events.js   # SoulStoneEvents 逻辑
├─ data/
│  ├─ curios/tags/items/
│  │  └─ soul_stone.json      # KJS 魂石自动写入的魂石栏标签（启动时生成/合并）
│  └─ vis_kubejs_soulstone/
│     └─ recipes/generated/   # 复合魂石自动配方（启动时生成，勿手改）
└─ assets/
   └─ <命名空间>/
      ├─ lang/
      │  ├─ zh_cn.json
      │  └─ en_us.json
      └─ textures/item/
         └─ <自定义纹理>.png
```

模组内置模板位于 jar 内：

```
assets/vis_kubejs_soulstone/textures/item/template/*.png
```

---

## 12. 调试命令与配置

需要权限等级 ≥ `debugPermissionLevel`（默认 2，可在 `config/vis_kubejs_soulstone-common.toml` 修改）：

| 命令 | 作用 |
|---|---|
| `/soulstone dump` | 打印自己的生效魂石、按触发器分组的能力（含优先级、剩余冷却）、挂起任务数与触发统计 |
| `/soulstone trace [on\|off]` | 开关逐能力 trace 计时（`on` 时统计每个触发器被执行的次数与平均耗时）；不带参数查看当前状态 |
| `/soulstone reset` | 清空触发统计与计时 |

配置项（`config/vis_kubejs_soulstone-common.toml`）：

| 键 | 默认 | 说明 |
|---|---|---|
| `debugPermissionLevel` | 2 | `/soulstone` 命令所需权限等级（0~4） |
| `traceEnabled` | false | 启动时是否默认开启 trace 计时 |

性能提示：所有 1.0.3 新触发器都有门闸（没有任何能力/脚本使用时不产生监听开销）；`schedule/repeat` 空队列时每 tick 只做一次空判断；压测可在超平坦世界用 100 只僵尸 + 多枚 tick 类魂石对比 Alt+K 关闭前后的 MSPT。

---

## 13. 版本记录

### 1.0.3（2026-12-16，最终版）

- 新增：复合材质帧插值（`.frameInterpolate`，默认开启）；
- 新增：14 个内置触发器（`effect_added / effect_applicable / effect_removed / block_placed / land / projectile_hit / projectile_fired / shield_block / level_up / item_crafted / mount / dismount / tame / biome_change`），共 34 个；
- 新增：`ctx.effects / effectInfo / setEffectDuration / targetHasTag / itemHasTag(1 参) / toggled / setToggled / cooldownLeft / setCooldown / message / sound / particle / raycast / schedule / repeat`；`event.cancelEvent()` 与同名委托；
- 新增：`.hidden() / .priority() / .radius() / .cooldownKey() / .inheritFilter() / .inheritExcept() / .recipe('shaped', pattern, keys)`；
- 新增：`/soulstone dump|trace|reset` 调试命令、通用配置、`AbilityStats` 触发统计；
- 新增 1 个 Mixin：`MobEffectInstanceAccessor`（`@Accessor("duration")`）；
- 行为变化：未知裸触发器从抛错改为告警一次并保留；现有默认材质复合魂石由硬切变为交叉淡化；
- 留待 1.1.0：`entity_near` 触发器、`.tooltip(...)` 动态描述行；
- **最终版补充**：新增模板 `colorful`、`hat`、`note`，更新 `ingot` 画面（共 49 个内置模板）；内置 10 张宇宙星光遮罩预设（灰度 5 + 彩色 5，见 2.6）；新增 `.renderMaskPreset() / .renderInset() / .renderCutout() / .renderBaseOverlay()` 渲染接口（遮罩按轮廓裁剪、内缩腐蚀、挖空、基础叠加；自定义贴图放 `kubejs/assets/<命名空间>/textures/...`，用 `命名空间:路径` 引用）；
- **最终版补充（顶层覆盖）**：新增 `.renderTopOverlay(预设名或'命名空间:mask/...')`——通过可选客户端 Mixin，在 Re-Avaritia 的模型画完星光/光晕后再画一层覆盖贴图，实现"边框/遮罩盖在星空上方"；不透明处遮住星空、透明处透出下方，不受 `.tint()` 染色；支持 `cosmic / eternal / hell / unstable / cosmic_arc / halo / halo_cosmic / halo_eternal` 模型；自定义图推荐放 `kubejs/assets/<命名空间>/textures/mask/...`；未安装 Re-Avaritia 时自动跳过（不会崩溃）；详见 2.6；
- 详细变更与英文摘要见工程根 `CHANGELOG.md`；1.0.2 基线源码留档于 `archive/vis_kubejs_soulstone-1.0.2-20261216/`，1.0.3 基线快照在 `archive/vis_kubejs_soulstone-1.0.3-20261216/`，最终版快照（含顶层覆盖）在 `archive/vis_kubejs_soulstone-1.0.3-20261216-final2/`；正式产物 `vis_kubejs_soulstone-1.0.3.jar`。

### 1.0.2

- 上一正式版本（详见 1.0.2 的留档源码与文档）。
