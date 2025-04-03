The following:

## Traits

- `ignore-resistances`
- `ignore-immunities`
- `absorb-half`: When applying damage, absorbs half as recovery to the source.
- `mental-damage`: When applying damage,  targets MP instead of HP.
- `non-lethal`: When applying damage, prevents it from reducing the target below 1 HP.
- `base`: When applying damage, do so without bonuses from the source.

## Bonuses

The following are flat damage bonuses which can be adjusted on actors:
- `all`
- `melee`
- `ranged`
- `spell`
- `arcane`
- `bow`
- `brawling`
- `dagger`
- `firearm`
- `flail`
- `heavy`
- `spear`
- `sword`
- `thrown`
- `physical`
- `air`
- `bolt`
- `dark`
- `earth`
- `fire`
- `ice`
- `light`
- `poison`
- `beast`
- `construct`
- `demon`
- `elemental`
- `humanoid`
- `monster`
- `plant`
- `undead`

They can be modified in active effects as follows:

- Source (Outgoing): `system.bonuses.damage.`
- Target (Incoming): `system.bonuses.incomingDamage`