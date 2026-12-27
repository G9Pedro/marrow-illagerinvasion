# Illager Invasion (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Illager Invasion in the game](./docs/cover.webp)

![front left](./docs/front_left.webp)

![front right](./docs/front_right.webp)

![imbuing](./docs/imbuing.webp)
<!-- /pictures -->

Ten new illagers and the surrendered, their weapons and magic, the imbuing table and new places to explore.
For vanilla Minecraft `26.4.1`, written in Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** an independent Marrow port of
> [Fuzss/illager-invasion](https://github.com/Fuzss/illager-invasion) (branch `26.2.x`, commit
> `1eadb2552999da9cc265be57fe294f313d8f9d97`, MIT). It is not made by, endorsed by, or
> affiliated with the upstream authors or Mojang Studios.

## What works

- **Mobs:** basher, provoker, marauder, necromancer, sorcerer, archivist, inquisitor, alchemist, firecaller,
  invoker and surrendered, with upstream's health, speed, damage, spells, cooldowns, experience and loot.
  Spawn eggs for all of them and for the illusioner.
- **Items:** platinum infused hatchet, horn of sight, illusionary dust, lost candle, magical fire charge,
  platinum and the other materials, berserking potions and their brewing.
- **Imbuing table:** raise one enchantment above its normal limit with a book of the same level and a
  hallowed gem. Click an item in your inventory to choose it, click the result to imbue.
- **World:** the illager fort, labyrinth, illusioner tower, sorcerer hut and firecaller hut with their loot,
  and the extra drops of pillagers, ravagers and illusioners.

## What is missing

- Which illagers join raids cannot be changed. Upstream has a switch for each. The vanilla
  illusioner does not join raids.
- Woodland mansions are left as they are in Minecraft.
- The only setting is the invoker's boss bar.
- The mobs are drawn from simple body parts, so their animations are simpler than upstream's.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Better than the original

- Magic fire always burns out. Upstream only removes it where fire is allowed to spread, so where the game
  rules forbid that it stays for good.

## Install

In the Marrow launcher, or `marrow add illagerinvasion`.

## Status

Tested with `marrow test`, `marrow check --strict-wiring`, `marrow pack`, a compile and a short fuzz.
Its in-game test, [`tests/e2e/illagerinvasion.json`](./tests/e2e/illagerinvasion.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream Illager Invasion assets and data: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
