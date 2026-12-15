# 游客岛的kjs魂石（vis_kubejs_soulstone）

用 KubeJS 的启动脚本创建「我的魂石」魂石：材质、属性、能力、复合继承、自动配方，全部由整合包作者在脚本里定义，不需要写 Java。

- **模组 id**：`vis_kubejs_soulstone`
- **前置**：`mine_fargo`（我的魂石）1.4.3+、`kubejs` 2001.6.5+；`curios` **可选**（有它时 KJS 魂石自动可装备到魂石栏，我的魂石自身 1.4.3 仍依赖 Curios）
- **版本**：1.0.2（Minecraft 1.20.1 / Forge 47.x）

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

**全部 46 个内置模板名**：

```
arrow        axe          ball         banana       block
bone         boots        bottle       bow          bowl
bullet       chestplate   creeper      crossbow     dragon
egg          emerald      exclamation  eye          fire
heart        helmet       hoe          horse        ingot
jelly        legging      lightning    monstrosity  none
pickaxe      pig          pot          question     rod
shield       shovel       shulker      silverfish   skeleton
staff        sword        trident      villager     x
zombie
```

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

### 2.6 通用渲染 loader（可选，可与无尽贪婪联动）

魂石可以给物品模型挂任意 Forge 模型 loader，用来调用其它模组的渲染效果。最典型的用法是
**Re-Avaritia（无尽贪婪：重生）的宇宙星光**：

```js
event.create('vis_soulstone:infinity_soul_stone', 'soul_stone')
  .template('ingot')
  .tint('#ffffff')
  .renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
```

- 第一个参数是 loader 完整 id（`命名空间:路径`）；
- 第二个参数是配置 JSON 字符串（必须是对象），会**原样合并进模型根对象**；也支持对象写法
  `.renderLoaderJson('avaritia:cosmic', { cosmic: { mask: '#mask' } })`；
- 配置里可用两个占位符：
  - `#mask`：该魂石图标轮廓的 mask 纹理；
  - `#icon`：该魂石最终使用的图标纹理；
- mask **默认自动生成**（按图标不透明像素，写到 `assets/<魂石命名空间>/textures/mask/<路径>_mask.png`）；
  想指定"只让某个特定区域发光"，用 `.renderMask('命名空间:mask/...')` 传自己的 mask 纹理：

```js
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderMask('mypack:mask/item/my_stone_glow')
```

- mask 会同时写进模型 `textures`，确保被图集拼接（否则 loader 找不到 sprite）；
- loader 所属模组未安装时**自动回退为普通模型**并告警，不会崩溃、不会硬前置；
- 这些 JSON 写法属于"高级直通"，除了宇宙星光，还可以用 `avaritia:eternal`、`avaritia:hell`、
  `avaritia:unstable`、`avaritia:halo` 等 Re-Avaritia 自带 loader，或其它模组注册的 loader；
- 渲染效果是**客户端**行为：模型与 mask 在客户端资源加载时生成，服务端只负责物品逻辑。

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
| `.cancel()` | 取消本次伤害事件 |
| `.run(ctx => { ... })` | 内联 JS，在条件/动作之后执行 |

> 伤害类动作只在带伤害事件的触发器（`attack`/`hurt`/`damage_final`）上生效；
> 其它触发器上它们只记录数值，不会造成伤害。需要主动伤害请用 `ctx.command('damage ...')`。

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
- 概率没通过时不会消耗冷却与限次。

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

### 4.4 默认材质：逐帧切换继承魂石的材质

不写 `.template(...)` 也不写 `.icon(...)` 时：

- 客户端资源重载时，按继承顺序把每个组成魂石的图标（模板染色 / 自定义纹理 / 我的魂石贴图）竖向拼成 spritesheet；
- 生成 `<命名空间>:textures/item/<路径>.png` 与 `.png.mcmeta`，逐帧循环；
- 每帧时长 `.frameTime(tick)`，默认 **20 tick（1 秒）**；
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






