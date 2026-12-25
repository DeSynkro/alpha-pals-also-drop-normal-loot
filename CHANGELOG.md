# Changelog

All notable changes to Alpha Pals Also Drop Normal Loot are recorded here.

## [1.2] - 2026-12-25

Updated for Palworld 1.1.1 (the 1.1 "Side by Side" update and its hotfix).

The game changed the drop table format. It now packs the items in each row without
gaps and adds a separate Area block for the World Tree drops, so every slot number
was rebuilt against the new table. Rows where the old table had a hole (for example
an item in slot 5 with slot 4 empty) previously used the old numbering.

- Regenerated all rows against the 1.1.1 game table.
- Added Golden Chikipi (new Pal): its Alpha now also drops Chikipi Poultry.
- Added Gloopie Primo's new level 70 row: its Alpha now also drops Gloopie Tentacle
  and Pal Fluid.
- Removed Astralym, the World Tree dragon, as the game no longer gives it a drop row.
- The World Tree Area drops are left alone. They are a separate set of fields and
  the Alpha version already carries the upgraded copies.
- Slot 10 is still never written, so Pals Drop Dog Coins stays compatible.

## [1.1] - 2026-11-11

Eight Alpha Pals were getting the drop chance but not the items.

When this mod re-enables a drop, it normally only changes the percentage, because
the game has already put a sensible quantity in the slot. On eight rows the game had
left the quantity at 0 to 0, so a 100% chance still produced nothing. Those rows now
copy the quantity across as well.

- Fixed: Silvance, Ancient Civilization Core
- Fixed: Croajiro, Ice Organ
- Fixed: Nitemary and Nitemary Primo, Dark Fragment
- Fixed: the Guard and Police bosses, their ammunition drops
- No other row changes. Every other drop rate and quantity is untouched.
- Reported by Zippy on the Steam Workshop page.

The generator now refuses to write a change that cannot produce at least one item,
so this class of mistake fails at build time instead of reaching players.

## [1.0] - 2026-10-10

First release.

- Alpha Pals now drop the loot from their normal counterpart as well as their own.
- Covers 319 Alpha rows across the ordinary Pal roster, and 31 rows above level 0,
  which is the World Tree bosses and the MimicDog ladder.
- 669 loot entries switched on in total. 579 of them are a drop chance changed on
  a slot the game had already filled and switched off, and 90 are items added into
  empty slots.
- Nothing that already drops is removed. Every drop the game had switched on is
  left exactly as it was.
- Slot 10 is never written, so this runs alongside the Pals Drop Dog Coins mod
  without either one undoing the other.
- Works with butchering. Butchering rolls the same drop table, so a captured Alpha
  gives a second chance at the same loot.