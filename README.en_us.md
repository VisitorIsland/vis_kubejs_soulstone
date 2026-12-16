# Vis KubeJS Soulstone — English Index

`vis_kubejs_soulstone` lets pack authors define **Mine Fargo** soul stones from KubeJS startup scripts:
textures, attributes, abilities, composite inheritance and auto recipes — no Java required.

- **Mod id**: `vis_kubejs_soulstone`
- **Requires**: `mine_fargo` 1.4.3+, `kubejs` 2001.6.5+ (`curios` is effectively required by Mine Fargo)
- **Minecraft**: 1.20.1 / Forge 47.x
- **Full documentation (Chinese)**: [README.zh_cn.md](README.zh_cn.md)
- **Version**: 1.0.3 — `mod_version` is only bumped when the user explicitly says so; see [Version history](#version-history) and `CHANGELOG.md`.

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
| Textures | 49 built-in templates + `.tint()`, or `.icon('ns:item/foo')`; additional templates are **auto-discovered** from any `default_soul_stone_<name>.png` under the mod assets or `kubejs/assets/<ns>/textures/` (1.0.3 final adds `colorful`, `hat`, `note` and updates the `ingot` artwork) |
| Attributes | `.attribute(id, amount, operation)` with addition / multiply_base / multiply_total; ids are resolved at runtime, so attributes from any mod work and unknown ones are skipped with a log warning |
| Abilities | declarative `AbilityBuilder` chain or inline JS `ctx => ...` |
| Triggers | **34** built-in triggers: attack, hurt, damage_final, kill, death, respawn, tick, second, use, use_block, finish_use, break_block, pickup, drop, heal, critical, exp, dimension, equip, unequip **+ 14 new in 1.0.3**: `effect_added`, `effect_applicable` (cancellable = immunity), `effect_removed`, `block_placed`, `land`, `projectile_hit`, `projectile_fired`, `shield_block`, `level_up`, `item_crafted`, `mount`, `dismount`, `tame`, `biome_change`; custom `modid:event` ids from other mods; unknown bare trigger names now log one warning instead of throwing |
| Conditions | chance, cooldown, limit, health, target type/tag, damage type/tag, effects, dimension, light, y, time, player state, main/off hand, trigger block / block tag, attribute above/below, item / item tag / stone requirements, effect count, JS predicate; **1.0.3 options**: `.priority(n)` (higher runs first per trigger), `.cooldownKey('x')` (shared key space `k:x`, usable from `ctx.setCooldown/cooldownLeft`), `.radius(r)` (reserved for 1.1.0 `entity_near`) |
| Actions | damage multipliers, armor penetration, invuln, lifesteal, heal, ignite, effects, knockback, exp, give item, set health, kill (standard death), direct damage / bypass, command, cancel |
| Area effects | `ctx.nearby(radius)`, `nearbyMonsters`, `nearbyAnimals`, `nearbyMinions`, `nearbyAllies`, `nearbyPlayers`, `nearbyWhere(radius, predicate)`; `ctx.modifyAttribute(entity, attr, amount, op, seconds)` applies a timed, non-stacking modifier (auto-removed on expiry) |
| Spatial queries | `ctx.inSight` / `outOfSight` (line of sight), `ctx.cone(radius, degrees[, flat])` and `*Where` predicate variants, `ctx.canSee` / `ctx.distanceTo` |
| Dynamic attributes | `.attributeWhen(id, amount, op, ctx => condition)`, `.attributeDynamic(id, ctx => value, op)`, `.attributeDynamicWhen(...)`; refreshed every `.attributeInterval(ticks)` (default 20) by a server-side manager, removed when the stone stops applying |
| Attribute / inventory / tag access | `ctx.attribute` / `attributeBase` / `attributeOf`, `ctx.inventory` / `armor` / `curios` / `countItem` / `countItemTag` / `hasItemTag` / `itemHasTag` / `entityHasTag`, `ctx.activeStones` / `stoneCount` / `hasStone` |
| Direct damage | `ctx.damage(target, amount, type[, source])`, `ctx.damageFormula(...)`, `ctx.damageBypass(...)`, `ctx.damageFormulaBypass(...)`; default source is the wearer, `null` means no source; bypass ignores i-frames only |
| Tick throttle | `tick` runs every 20 ticks by default (per-stone `.tickInterval(n)`, per-ability `.interval(n)`) |
| Script naming | `.name(...)` / `.desc(...)` with optional language codes; overrides display name/tooltip at runtime and auto-generates `assets/vis_kubejs_soulstone/lang/<lang>.json` (merged with the mod's own lang) |
| Render loaders | `.renderLoader(loaderId, json)` passes any Forge model loader through to the item model (e.g. Avaritia's `avaritia:cosmic` starlight); `#mask` / `#icon` placeholders; **1.0.3 final**: `.renderMaskPreset(name)`, `.renderInset(n)`, `.renderCutout(nameOrId)`, `.renderBaseOverlay(nameOrId)`, `.renderTopOverlay(nameOrId)` (see "Render loaders, cosmic masks and top overlay" below); falls back to a plain model when the loader's mod is not installed |
| Composites | recursive inheritance (dedup + cycle detection), aggregate expansion, auto shapeless recipe (≤9), inherited tooltips; **1.0.3**: `.hidden()` (not in creative tab, still registered/givable), `.inheritFilter('attribute' \| 'ability' \| 'description', ...)`, `.inheritExcept('description' \| 'ns:id' \| 'ns:id#N', ...)` (blacklist mixed forms; filter first, then except; `components()` stays unfiltered), `.recipe('shaped', pattern, keys)` (1–3 rows of equal width, space = empty, `#tag` supported, overrides the automatic shapeless recipe) |
| Easter egg stones | `.easterEgg()` marks a stone so its attributes/abilities are **not** inherited by the Soul of Inolia; easter composites may only inherit easter stones, non-easter composites may not inherit easter stones, otherwise the stone is not registered (startup log explains why) |
| Composite texture | animated spritesheet cycling every inherited stone's icon (`frameTime`, default 20 ticks); **1.0.3**: cross-fade interpolation on by default via `.frameInterpolate(boolean)` (`"interpolate": true` in `.mcmeta`; pass `false` for the old hard cut) |
| Compat | Soul of Inolia, chest / ender chest soul stones, Alt+K toggles; when Curios is present every KJS soul stone automatically implements `ICurioItem` **and** is written into the `curios:soul_stone` item tag (Curios 5.x validates slots by tag), so it can be equipped in the soul stone slot with no manual tags, scripts or setup |
| Equip exclusivity | A stone and a composite sharing that leaf can never be active at the same time: equipping is denied in both directions (leaf ↔ composite, composite ↔ composite sharing a leaf, duplicate copies), so attributes are never counted twice |
| Events | `SoulStoneEvents.*` (**34** server events) with `event.has(id)`; 1.0.3 adds the 14 triggers above, `event.cancelEvent()`, `event.targetHasTag / itemHasTag(tag)`, `effects() / effectInfo(id) / setEffectDuration(id, ticks)`, `cooldownLeft / setCooldown / toggled / setToggled`, `message / sound / particle / raycast / schedule / repeat` (same as `ctx`) |
| Event data (`ctx` / `event`) | **1.0.3**: `effects()` → JS array `[{id, duration, amplifier, beneficial}]`; `effectInfo(id)`; `setEffectDuration(id, ticks)` (only duration, `-1` = infinite, re-syncs the vanilla effect packet, implemented with the new `MobEffectInstanceAccessor` Mixin); `targetHasTag(tag)` / `itemHasTag(tag)` (1-arg overloads); `toggled()` / `setToggled(bool)` (persistent per-entity × per-ability, NBT `vis_kubejs_soulstone:toggle:<stone>#<index>`); `cooldownLeft(id)` / `setCooldown(id, sec)`; `message(text[, actionbar])`; `sound(id, vol, pitch)` (wearer's client only); `particle(id, count, spread)` (parameterless particles only); `raycast(distance[, throughBlocks])` → `{entity, block, blockId, hitPos, distance}` or `null`; `schedule(delay, fn)`; `repeat(times, interval, fn)` → handle with `cancel()` (max 64 pending tasks per entity, cleared on death/removal/logout/dimension change/server stop/datapack reload, not persisted). New triggers expose a `TriggerExtra` object via `event.getExtra()` (`entity, living, item, blockState, blockPos, effect, duration, amplifier, beneficial, source, oldDuration, oldAmplifier, reason, instance, entityType, distance, damageMultiplier, damage, originalDamage, oldLevel, newLevel, from, to`) |
| Debug | **1.0.3**: `/soulstone dump`, `/soulstone trace [on\|off]`, `/soulstone reset` (permission level from common config `debugPermissionLevel`, default 2; `traceEnabled` default false); `AbilityStats` per-trigger counters; trigger gate short-circuits unused triggers |
| Java API | `SoulStoneAPI` — query active stones, fire custom triggers |

---

## Render loaders, cosmic masks and top overlay (1.0.3 final)

Avaritia's `avaritia:cosmic` loader renders the **base icon first and the starlight after it** (the stars are always drawn above the icon), and its fragment shader uses `col.a *= mask.r * opacity` — only the **red channel** of the mask texture is read (not alpha, not RGB colour). To keep a border, the mask must therefore be non-zero only **inside** the border; the border itself comes from the base icon (the 1.0.3 templates `colorful` / `hat` / `note` / `ingot` already carry that border). Avaritia has no model-level option to draw another layer after the starlight, so this mod provides an optional client hook: **`.renderTopOverlay(...)`** draws a cover texture after Avaritia's model render (base icon → starlight/halo → top overlay).

Built-in mask presets live in the mod jar at `assets/vis_kubejs_soulstone/textures/mask/render/` (17×17):
`inside` (everything inside the frame), `border` (frame only), `thick_frame`, `stent` (frame + centre bar), `nobone` (everything except the centre bar), plus the coloured shape variants `colorful_inside`, `colorful_border`, `colorful_thick_frame`, `colorful_stent`, `colorful_nobone`.

```js
event.create('vis_soulstone:cosmic_soul_stone', 'soul_stone')
  .template('hat')
  .tint('#ffffff')
  .renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
  .renderMaskPreset('inside')     // starlight only inside the border
```

- `.renderMaskPreset(name)`: built-in preset name (a value containing `:` is treated as a custom `ns:path` mask, same as `.renderMask`)
- `.renderMask('ns:path')`: fully custom mask (used as-is, no silhouette clipping) — existing option
- `.renderInset(n)`: erode the mask inward by `n` pixels (0–8), keeping the outer icon rim untouched
- `.renderCutout(nameOrId)`: cut-out — pixels where the cut-out texture "exists" (alpha > 0 and not pure black) get no starlight
- `.renderBaseOverlay(nameOrId)`: composites the overlay texture into the base icon (layer0) **below** the starlight, alpha over — this is not a top cover and is affected by `.tint()`; with no explicit mask the auto mask avoids the overlay-covered pixels. Use `.renderTopOverlay()` if you want the frame above the starlight
- `.renderTopOverlay(nameOrId)`: **optional client hook** that draws the texture after Avaritia's model render (base icon → starlight/halo → top overlay). Opaque pixels cover both the starlight and the base icon; transparent pixels reveal them. The texture is **not** used as a cosmic mask, is **not** composited into the base icon, and is **not tinted** by `.tint()`. Built-in preset names (especially the coloured ones, e.g. `colorful_border`) and custom `ns:path` values are accepted. It is drawn as cutout (use alpha 0/255), works for static and animated composite icons, and is supported for Avaritia's `cosmic`, `eternal`, `hell`, `unstable`, `cosmic_arc`, `halo`, `halo_cosmic` and `halo_eternal` models. It requires Re-Avaritia on the client and an Avaritia loader; without Re-Avaritia the optional mixin is skipped (`require = 0`, no crash). If `renderLoader` is not `avaritia:*`, a warning is logged during asset generation
- Presets are automatically **clipped to the current icon silhouette**; masks are also written into the model `textures` map so they are stitched into the atlas
- Default behaviour is unchanged when none of the new options are used: the mask follows the whole icon silhouette

```js
// True top overlay: draw the coloured frame above the starlight (requires Re-Avaritia)
.template('colorful')
.tint('#ffffff')
.renderLoader('avaritia:cosmic', '{"cosmic":{"mask":"#mask"}}')
.renderTopOverlay('colorful_border')     // opaque frame covers the stars; transparent pixels reveal them
```

The top overlay can be combined with `.renderMaskPreset()` / `.renderInset()` / `.renderCutout()`, or used without any mask: the default mask is the whole icon silhouette and the top overlay covers the frame/artwork.

**Custom textures (player-provided)**: put PNG files under `kubejs/assets/<any_namespace>/textures/...`, for example `kubejs/assets/mypack/textures/mask/item/my_stone_glow.png`, and reference them as `'mypack:mask/item/my_stone_glow'` (no `textures/` prefix and no `.png` suffix). `.renderMaskPreset('ns:path')`, `.renderCutout('ns:path')`, `.renderBaseOverlay('ns:path')` and `.renderTopOverlay('ns:path')` all accept this form. The same path convention is used by the existing `.renderMask()`. Note: custom textures that take part in clipping/inset/cut-out/base-overlay processing must be readable at generation time (`kubejs/assets/<ns>/textures/...` or the mod jar); textures that only exist in a third-party resource pack cannot be read at that stage and will be skipped with a one-time client log warning. A plain `.renderMask('ns:path')` used as-is is not affected. **Top overlay textures** are looked up in the blocks atlas at render time rather than read at generation time, so they must be in a stitched directory: recommended `kubejs/assets/<ns>/textures/mask/...` referenced as `ns:mask/...` (Avaritia's atlas config stitches `textures/mask/**` across all namespaces). Missing top overlay sprites are skipped with a one-time warning.

Caveats:
- If you configure mask options without `#mask` in the loader JSON, the mask is not used (a client-side warning is logged once) — keep `#mask` in the config.
- `.renderBaseOverlay()` supports static icons only (template or `.icon()`); animated composite stones log a warning and ignore the overlay.
- `.tint()` also applies to the composited base icon, so use `.tint('#ffffff')` with coloured overlay art.
- The coloured presets only carry their shape when used directly as a mask (only R matters); use the grey presets for masks, or composite the coloured art with `.renderBaseOverlay()`.
- `#icon` resolves to the final base texture (the composited icon when `.renderBaseOverlay()` is used).
- `.renderTopOverlay()` is client-side and only takes effect with Re-Avaritia installed and an Avaritia loader; without Re-Avaritia it is skipped safely.
- The top overlay is drawn as cutout with an un-tinted white colour: use binary alpha (0/255); `.tint()` does not affect this layer.
- `.renderTopOverlay()` is implemented against Re-Avaritia 1.4.5's `*BakeModel.renderItem` signatures (`require = 0`); if a future version changes them, the overlay is skipped (a warning is logged if `WrappedItemModel.bakeItem` cannot be called).
- `.renderBaseOverlay()` remains a base-layer composite below the starlight and only supports static icons; do not confuse it with `.renderTopOverlay()`.

---

## Compatibility notes

- **Mine Fargo integration**: 3 minimal Mixin injections into `mine_fargo` (minimum `1.4.3`); they are **optional** (`require = 0`) and the mod probes them at startup — a future Mine Fargo refactor only logs a warning instead of crashing, so the version is not pinned.
- KubeJS stones are registered into `SoulSettings`, so they automatically appear in the Alt+K menu, are inherited by the Soul of Inolia, and can be stored inside chest / ender chest soul stones.
- The Alt+K menu groups stones by **namespace** (KubeJS items are not separate mods), so using one namespace for all stones is recommended.

## Known limitations

1. Mine Fargo already double-counts aggregate + leaf attributes for the Soul of Inolia; we only remove *our* composites and easter egg stones from that list.
2. Animated frames are skipped if a component's texture cannot be read from `kubejs/assets` or the owning mod jar.
3. `tick` runs every 20 ticks by default for players and mobs; non-player entities are sampled per second, so custom intervals below 20 ticks are rounded up.
4. Dynamic/conditional attributes refresh on their interval (default 20 ticks), so they can lag up to ~1 second; they are server-side and not shown in the tooltip.
5. `damageBypass` only bypasses invulnerability frames; mob damage immunities (e.g. fire immunity) still apply.
6. Composites ignore their own `attribute` / `ability` declarations.
7. Inline JS abilities run server-side only.
8. Curios is **optional for this mod**: without it the mod still loads (soul stones simply cannot be equipped); with it, every KJS soul stone is auto-equippable in the `soul_stone` slot — the mod generates/merges `kubejs/data/curios/tags/items/soul_stone.json` on startup, so no setup is needed. Mine Fargo 1.4.3 itself still requires Curios, so in practice it is always present.
8. Attributes and template textures are resolved lazily: a wrong attribute id or a template that is not auto-discovered never aborts startup — it logs a warning (attributes are skipped, templates fall back to the conventional asset path).
9. **Not implemented yet (deferred to 1.1.0)**: the `entity_near` trigger (`.radius()` is registered but unused) and `.tooltip(ctx => String)` dynamic tooltip lines.
10. **`level_up` / `biome_change`** are sampled once per second on the player `second` branch (up to ~1 s latency); the first observation only sets the baseline; dimension change / respawn / logout resets it.
11. **`effect_removed.reason`** is inferred: `expired` from `Expired`; otherwise `death` if the entity is dying, `expired` if the remaining duration ≤ 0, else `removed`; Remove + Expired in the same tick fire only once.
12. **`effect_applicable` re-entry guard**: effects applied by the engine's own `.effect()/selfEffect()` do not re-trigger `effect_added / effect_applicable / effect_removed`.
13. **Scheduled tasks are not persisted** and are cleared on server stop, re-login and `/reload` (datapack sync); at most 64 pending tasks per entity.
14. **Client feedback** (`message / sound / particle`) only works for `ServerPlayer` wearers; `particle` only accepts parameterless particles (`SimpleParticleType`).
15. **`inheritFilter('attribute')` edge case**: a leaf whose attributes are filtered out still appears in `ctx.activeStones()` / `event.has()` (it may still provide abilities or description) — it simply does not contribute attributes or dynamic attributes.
16. **Composite `.mcmeta` interpolation** is written during startup resource generation; restart (not `/reload`) after changing scripts. Old `.mcmeta` files are overwritten automatically.
17. **Render mask options** (`.renderMaskPreset` / `.renderInset` / `.renderCutout`) only take effect if the loader config contains the `#mask` placeholder (a warning is logged once otherwise).
18. **`.renderBaseOverlay()`** only supports static icons; animated composite stones ignore it with a warning. `.tint()` applies to the composited base icon as well (use `.tint('#ffffff')` for coloured overlays).
19. **Coloured mask presets** only use their red channel when used directly as cosmic masks — use the grey presets for masks or composite the coloured art with `.renderBaseOverlay()`.
20. **`.renderTopOverlay()`** requires Re-Avaritia on the client plus an Avaritia loader. The optional client mixin skips when Avaritia is absent; it targets Re-Avaritia 1.4.5's `*BakeModel.renderItem` and calls its `WrappedItemModel.bakeItem` via reflection. `require = 0` means a future incompatible Avaritia version skips the overlay instead of crashing (one warning if `bakeItem` is unavailable).
21. **Top overlay transparency/colour**: drawn as cutout and **not tinted** by `.tint()`; use binary alpha (0/255). Custom overlay textures must be stitched into the blocks atlas under `textures/mask/...` (recommended `kubejs/assets/<ns>/textures/mask/...`); otherwise they are skipped with a one-time warning.
22. **`.renderBaseOverlay()` vs `.renderTopOverlay()`**: base overlay is baked into layer0 below the starlight, is tinted, and supports only static icons; top overlay is drawn after the starlight, keeps its own colours, and also works with animated composite icons.

---

## Version history

### 1.0.3 (released 2026-12-16)

- Frame interpolation for composite textures (`.frameInterpolate`, default on).
- 14 new built-in triggers (34 total): `effect_added`, `effect_applicable`, `effect_removed`, `block_placed`, `land`, `projectile_hit`, `projectile_fired`, `shield_block`, `level_up`, `item_crafted`, `mount`, `dismount`, `tame`, `biome_change`.
- New `ctx` / event APIs: `effects`, `effectInfo`, `setEffectDuration`, `targetHasTag`, `itemHasTag(tag)`, `toggled`, `setToggled`, `cooldownLeft`, `setCooldown`, `message`, `sound`, `particle`, `raycast`, `schedule`, `repeat`, `event.cancelEvent()`.
- New builder options: `.hidden()`, `.priority()`, `.radius()`, `.cooldownKey()`, `.inheritFilter()`, `.inheritExcept()`, `.recipe('shaped', pattern, keys)`.
- Debug: `/soulstone dump|trace|reset`, common config, `AbilityStats`.
- New Mixin: `MobEffectInstanceAccessor` (`@Accessor("duration")`).
- Behaviour change: unknown bare trigger names warn once instead of throwing; existing composite stones cross-fade by default (opt out with `.frameInterpolate(false)`).
- Deferred to 1.1.0: `entity_near`, `.tooltip(...)`.
- **1.0.3 final additions**: new templates `colorful`, `hat`, `note` and updated `ingot` artwork (49 built-in templates); 10 built-in cosmic mask presets (5 grey + 5 coloured, see "Render loaders, cosmic masks and top overlay"); new builder options `.renderMaskPreset()`, `.renderInset()`, `.renderCutout()`, `.renderBaseOverlay()` (preset masks clipped to the icon silhouette, inset erosion, cut-out, base-icon overlay; custom textures under `kubejs/assets/<ns>/textures/...` referenced as `ns:path`).
- **1.0.3 final additions (top overlay)**: `.renderTopOverlay(nameOrId)` — an optional client-side mixin draws the overlay texture after Avaritia's model render, so a frame/mask covers the starlight (opaque pixels hide it, transparent pixels reveal it); it is not a cosmic mask, is not composited into the base icon and is not tinted. Supported for Avaritia's `cosmic`, `eternal`, `hell`, `unstable`, `cosmic_arc`, `halo`, `halo_cosmic` and `halo_eternal` models; custom overlay textures go under `kubejs/assets/<ns>/textures/mask/...` and are referenced as `ns:mask/...`. Skipped safely when Re-Avaritia is not installed. See the section above.
- Baseline 1.0.2 source archived at `archive/vis_kubejs_soulstone-1.0.2-20261216/`; 1.0.3 baseline snapshot at `archive/vis_kubejs_soulstone-1.0.3-20261216/`; 1.0.3 final snapshot (including top overlay) at `archive/vis_kubejs_soulstone-1.0.3-20261216-final2/`; release artifact `vis_kubejs_soulstone-1.0.3.jar`. See `CHANGELOG.md` for details.

### 1.0.2

- Previous released version (see the archived 1.0.2 source and docs).

## License

All Rights Reserved.
