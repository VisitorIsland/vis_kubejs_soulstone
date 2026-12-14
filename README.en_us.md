# Vis KubeJS Soulstone — English Index

`vis_kubejs_soulstone` lets pack authors define **Mine Fargo** soul stones from KubeJS startup scripts:
textures, attributes, abilities, composite inheritance and auto recipes — no Java required.

- **Mod id**: `vis_kubejs_soulstone`
- **Requires**: `mine_fargo` 1.4.3+, `kubejs` 2001.6.5+ (`curios` is effectively required by Mine Fargo)
- **Minecraft**: 1.20.1 / Forge 47.x
- **Full documentation (Chinese)**: [README.zh_cn.md](README.zh_cn.md)

---

## Quick start

`kubejs/startup_scripts/soul_stones.js`

```js
StartupEvents.registry('item', event => {
  event.create('vis_soulstone:visitor0_soul_stone', 'soul_stone')
    .template('block')
    .tint('#8bf484')
    .descColor('#8bf484')
    .attribute('minecraft:generic.attack_damage', 10, 'addition')
    .ability('attack').chance(0.1).damageMultiply(1.1).end()
})
```

`kubejs/assets/vis_soulstone/lang/en_us.json`

```json
{
  "item.vis_soulstone.visitor0_soul_stone": "Visitor 0 Soul Stone",
  "tooltip.vis_soulstone.visitor0_soul_stone.desc": "Adds 10 attack damage; 10% chance to deal 10% extra damage."
}
```

Composite soul stone:

```js
event.create('vis_soulstone:miner_soul_stone', 'soul_stone')
  .inherit('mine_fargo:coal_soul_stone', 'mine_fargo:iron_soul_stone')
  .recipe()
```

Server script events:

```js
SoulStoneEvents.attack(event => {
  if (!event.has('vis_soulstone:visitor0_soul_stone')) return
  event.addDamage(1)
})
```

---

## Feature summary

| Area | Details |
|---|---|
| Item type | `'soul_stone'` builder type for `StartupEvents.registry('item')` |
| Id rule | path **must** end with `_soul_stone` |
| Textures | 46 built-in greyscale templates + `.tint()`, or `.icon('ns:item/foo')`; additional templates are **auto-discovered** from any `default_soul_stone_<name>.png` under the mod assets or `kubejs/assets/<ns>/textures/` |
| Attributes | `.attribute(id, amount, operation)` with addition / multiply_base / multiply_total; ids are resolved at runtime, so attributes from any mod work and unknown ones are skipped with a log warning |
| Abilities | declarative `AbilityBuilder` chain or inline JS `ctx => ...` |
| Triggers | 20 built-in triggers (attack, hurt, damage_final, kill, death, tick, use, …) + custom ids from other mods |
| Conditions | chance, cooldown, limit, health, target type/tag, damage type/tag, effects, dimension, light, y, time, player state, main/off hand, trigger block / block tag, JS predicate |
| Actions | damage multipliers, armor penetration, invuln, lifesteal, heal, ignite, effects, knockback, exp, give item, set health, kill (standard death), command, cancel |
| Area effects | `ctx.nearby(radius)`, `nearbyMonsters`, `nearbyAnimals`, `nearbyMinions`, `nearbyAllies`, `nearbyPlayers`, `nearbyWhere(radius, predicate)`; `ctx.modifyAttribute(entity, attr, amount, op, seconds)` applies a timed, non-stacking modifier (auto-removed on expiry) |
| Render loaders | `.renderLoader(loaderId, json)` passes any Forge model loader through to the item model (e.g. Avaritia's `avaritia:cosmic` starlight); `.renderMask('ns:mask/...')` or auto mask from the icon alpha; `#mask` / `#icon` placeholders; falls back to a plain model when the loader's mod is not installed |
| Composites | recursive inheritance (dedup + cycle detection), aggregate expansion, auto shapeless recipe (≤9), inherited tooltips |
| Easter egg stones | `.easterEgg()` marks a stone so its attributes/abilities are **not** inherited by the Soul of Inolia; easter composites may only inherit easter stones, non-easter composites may not inherit easter stones, otherwise the stone is not registered (startup log explains why) |
| Composite texture | animated spritesheet cycling every inherited stone's icon (`frameTime`, default 20 ticks) |
| Compat | Soul of Inolia, chest / ender chest soul stones, Alt+K toggles; when Curios is present every KJS soul stone automatically implements `ICurioItem` **and** is written into the `curios:soul_stone` item tag (Curios 5.x validates slots by tag), so it can be equipped in the soul stone slot with no manual tags, scripts or setup |
| Equip exclusivity | A stone and a composite sharing that leaf can never be active at the same time: equipping is denied in both directions (leaf ↔ composite, composite ↔ composite sharing a leaf, duplicate copies), so attributes are never counted twice |
| Events | `SoulStoneEvents.*` (20 server events) with `event.has(id)` |
| Java API | `SoulStoneAPI` — query active stones, fire custom triggers |

---

## Compatibility notes

- **Mine Fargo integration**: 3 minimal Mixin injections into `mine_fargo` **1.4.3** (pinned). If Mine Fargo changes those methods, the game fails loudly instead of silently misbehaving.
- KubeJS stones are registered into `SoulSettings`, so they automatically appear in the Alt+K menu, are inherited by the Soul of Inolia, and can be stored inside chest / ender chest soul stones.
- The Alt+K menu groups stones by **namespace** (KubeJS items are not separate mods), so using one namespace for all stones is recommended.

## Known limitations

1. Mine Fargo already double-counts aggregate + leaf attributes for the Soul of Inolia; we only remove *our* composites and easter egg stones from that list.
2. Animated frames are skipped if a component's texture cannot be read from `kubejs/assets` or the owning mod jar.
3. `tick` fires every tick for players and once per second for non-player entities.
4. Composites ignore their own `attribute` / `ability` declarations.
5. Inline JS abilities run server-side only.
6. Curios is **optional for this mod**: without it the mod still loads (soul stones simply cannot be equipped); with it, every KJS soul stone is auto-equippable in the `soul_stone` slot — the mod generates/merges `kubejs/data/curios/tags/items/soul_stone.json` on startup, so no setup is needed. Mine Fargo 1.4.3 itself still requires Curios, so in practice it is always present.
8. Attributes and template textures are resolved lazily: a wrong attribute id or a template that is not auto-discovered never aborts startup — it logs a warning (attributes are skipped, templates fall back to the conventional asset path).

## License

All Rights Reserved.
