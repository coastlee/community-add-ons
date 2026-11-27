# Knave 2e

A desktop-first Grimoire character sheet for *Knave: Second Edition*. It
tracks the six abilities, armor, hit points, advancement, the shared
inventory-and-wound slot economy, and optional capacity from carriers and
vehicles. It intentionally contains no rules text, artwork, compatibility
logo, or imitation of the printed character sheet.

## Licence

This sheet uses the general concepts and game mechanics of *Knave: Second
Edition* under the
[Knave 2e Third Party License](https://questingblog.com/knave-2e-creator-kit/).
The authoritative license and optional compatibility assets are distributed in
the creator kit linked from that page.

Knave 2e for Grimoire is an independent production of coastlee and is not
affiliated with Questing Beast LLC.

The game itself and its free official character sheet are available from the
[official Knave: Second Edition page](https://questingbeast.itch.io/knave-second-edition).

## Design notes

- The custom layout uses an original adventurer's-ledger presentation, with a
  desktop grid and a safe single-column fallback for narrow screens.
- The stylesheet uses Grimoire's theme tokens so it follows the reader's light
  or dark theme.
- The dedicated phone layout divides play into Main, Gear, Vehicles, and Notes
  tabs. Inventory and vehicle rows use touch-friendly cards, with the native
  table retained in a collapsed section for adding, reordering, and removing
  rows.
- Armor Class and Armor Points remain editable rather than assuming equipment.
- Experience tracks the published level thresholds and calls out when the
  character has enough XP to advance. Level 10 is treated as the maximum.
- Base inventory capacity is calculated as 10 plus Constitution.
- Each carrier or vehicle records its own extra capacity. Its Active toggle
  controls whether that capacity is included in the character's current total.
- Items and wounds share one ordered list so both consume the same slot budget.
- The sheet has no bundled content pack; players enter their own equipment and
  other game content.
