# Illager Invasion parity

- **Upstream:** `https://github.com/Fuzss/illager-invasion`, commit `1eadb2552999da9cc265be57fe294f313d8f9d97` (branch `26.2.x`)
- **Target:** Minecraft `26.4.1`, Marrow SDK `^0.3.18`
- **Mod id:** `illagerinvasion`, as upstream.

## Mobs

A Marrow mob has no goals of its own, so the server drives each mob while at least one player sees it.
Nothing runs for a mob nobody sees.

| Upstream | Here |
|---|---|
| Health, speed, damage, spell timings, cooldowns, experience, loot tables | Same numbers |
| Targets players, villagers, wandering traders and iron golems; strikes back | Same. Other illagers are not called to help |
| Casters keep away from players | Same idea, simpler paths |
| Villagers run from the new illagers | Not ported: they do not |
| Shields of the basher and inquisitor, stun, the inquisitor breaking doors, leaves and webs | Same |
| Necromancer and invoker shields | Same |
| Surrendered fly through blocks | They fly, but do not pass through blocks |
| Invoker fangs | Vanilla evoker fangs, so without the push, own texture and sound |
| Alchemist removes potion clouds and is immune to poison | Not ported |
| Archivist enchants any weapon in either hand, a crossbow with piercing or multishot | Main hand only, the listed bows, axes and swords, crossbow with piercing |
| Basher and inquisitor shields stop arrows and blows from the living | Also other projectiles of an attacker |
| A called soul's invoker is remembered across a reload | Only its remaining lifetime |
| Invoker boss bar, and option `invokerBossBar` (on) | Same, also switched off while a bar is showing |
| Entity models and animations | Body parts drawn as items on each mob: walking, casting, attacking, stunned and crossed arms |
| Changes to the vanilla illusioner | Not ported. It has a spawn egg and the extra drops |

## Items and blocks

| Upstream | Here |
|---|---|
| Hatchet: melee and thrown after 10 ticks of drawing | Same. Trident enchantments on a thrown hatchet were not checked |
| Horn of sight, illusionary dust, magical fire charge | Same |
| Lost candle names an ore nearby, in the block's map colour | Same search. Plain colour. Ores are the blocks whose name ends in `_ore`, and ancient debris |
| Imbuing table holds the three stacks and gives them back on close | The stacks never leave your inventory: the screen only marks them |
| Imbuing limits come from a data map, which packs can change | Upstream's values are built in |
| Magic fire burns all but illagers, removed after 300 to 399 ticks where fire may spread | Burns all but illagers, removed after 300 to 399 ticks. Fire left from an earlier session goes out on a random tick |
| Potions, brewing, recipes, advancements, platinum armor trim | Same. The trim shows when worn. Platinum trimmed armor has Minecraft's untrimmed icon, as showing the trim would mean replacing Minecraft's armor item definitions, which breaks other mods and resource packs |

## World

| Upstream | Here |
|---|---|
| Five new structures, their loot and the mobs in them | Same data |
| Extra drops from pillagers, ravagers and illusioners | Same tables, added on loot |
| New illagers in raid waves | Same counts per wave. The invoker stays out, upstream's default |
| Vanilla illusioner in raid waves | Not ported: `set_entity_raider` takes only the mod's own entities |
| Option `participateInRaids` for each illager | Not there: raid waves are part of the mod's content and no operation changes them in a running game |
| New illagers in woodland mansion rooms | Not ported: needs a structure processor that Marrow mods cannot add |
