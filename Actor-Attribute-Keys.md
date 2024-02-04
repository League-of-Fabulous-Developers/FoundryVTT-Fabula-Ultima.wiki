# Attribute Keys

These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

## Characters and NPCs

Determining the actor type can be accessed through: `actor.type`

Both Characters, Companions, NPCs share similar data structures.

(*) - Attributes cannot be edited and are not visible unless automation is turned off in system settings.

### Actor Attributes

#### Main Stat Attributes

- Replace `<key>` with one of the following: `dex, ins, mig, wlp`
  - Base: `system.attributes.<key>.base`
  - Current*: `system.attributes.<key>.current`
  - Bonus: `system.attributes.<key>.bonus`

#### Resource Attributes

- Level: `system.level.value`
- HP Current: `system.resources.hp.value`
- HP Bonus: `system.resources.hp.bonus`
- MP Current: `system.resources.mp.value`
- MP Bonus: `system.resources.mp.bonus`
- IP Current: `system.resources.ip.value`
- IP Bonus: `system.resources.ip.bonus`
- Initiative Bonus: `system.derived.init.bonus`
- Defense Bonus: `system.derived.def.bonus`
- Magic Defense Bonus: `system.derived.mdef.bonus`
- Fabula Points: `system.resources.fp.value`
- Resource Points Name 1: `system.resources.rp1.name`
- Resource Points Value 1: `system.resources.rp1.value`
- Resource Points Name 2: `system.resources.rp2.name`
- Resource Points Value 2: `system.resources.rp2.value`
- Resource Points Name 3: `system.resources.rp3.name`
- Resource Points Value 3: `system.resources.rp3.value`

#### Derived Stats*

- HP Max*: `system.resources.hp.max`
- MP Max*: `system.resources.mp.max`
- IP Max*: `system.resources.ip.max`
- Initiative Current*: `system.derived.init.value`
- Defense Current*: `system.derived.def.value`
- Magic Defense Current*: `system.derived.mdef.value`

#### Affinity

- Physical: `system.affinities.phys`
- Air: `system.affinities.air`
- Bolt: `system.affinities.bolt`
- Dark: `system.affinities.dark`
- Earth: `system.affinities.earth`
- Fire: `system.affinities.fire`
- Ice: `system.affinities.ice`
- Light: `system.affinities.light`
- Poison: `system.affinities.poison`

#### Affinity Types

- Vulnerable = `-1`
- Normal = `0`
- Resistance = `1`
- Immunity = `2`
- Absorption = `3`
- Repulsion = `4`

#### Example: Editing Affinities

- (Global) Base affinities: `system.affinities.<key>.base`
- Current affinities*: `system.affinities.<key>.current`
- Modifier: `system.affinities.<key>.bonus`

To edit current affinities with active effects:

- Attribute Key: `system.resource.affinities.<key>.bonus`
- Choose `Override` under `Change Mode`
- Adjust `Effect Value` to the desired affinity type value.

#### Global Accuracy Bonuses

- Accuracy Check: `system.accuracy.bonuses.accuracyCheck`
- Magic Check: `system.accuracy.bonuses.magicCheck`
- Opposed Check: `system.accuracy.bonuses.opposedCheck`
- Open Check: `system.accuracy.bonuses.openCheck`
- Arcane: `system.accuracy.bonuses.arcane`
- Bow: `system.accuracy.bonuses.bow`
- Brawling: `system.accuracy.bonuses.brawling`
- Dagger: `system.accuracy.bonuses.dagger`
- Firearm: `system.accuracy.bonuses.firearm`
- Flail: `system.accuracy.bonuses.flail`
- Heavy: `system.accuracy.bonuses.heavy`
- Spear: `system.accuracy.bonuses.spear`
- Sword: `system.accuracy.bonuses.sword`
- Thrown: `system.accuracy.bonuses.thrown`

#### Global Damage Bonuses

- Physical: `system.bonuses.damage.physical`
- Magic: `system.bonuses.damage.magic`
- Arcane: `system.bonuses.damage.arcane`
- Bow: `system.bonuses.damage.bow`
- Brawling: `system.bonuses.damage.brawling`
- Dagger: `system.bonuses.damage.dagger`
- Firearm: `system.bonuses.damage.firearm`
- Flail: `system.bonuses.damage.flail`
- Heavy: `system.bonuses.damage.heavy`
- Spear: `system.bonuses.damage.spear`
- Sword: `system.bonuses.damage.sword`
- Thrown: `system.bonuses.damage.thrown`

#### Example: Granting "Melee Weapon Mastery"

This skill provides an SL bonus to all **melee** weapons.
This is how you'd create the following active effect.

### Character Specific Attributes

#### Character Statistics

- Current Zenit: `resources.zenit.value`
- Current Experience: `system.resources.exp.value`
- Identity: `system.resources.identity.value`
- Pronouns: `system.resources.pronouns.value`
- Theme: `system.resources.theme.value`
- Origin: `system.resources.origin.value`

#### Bonds

- Replace `<key>` with one of the numbers [0, 1, 2, 3, 4, 5] corresponding to the bond you wish to modify within the list.
  - Bond Name: `system.resources.bonds.<key>.name`
  - Admiration/Inferiority: `system.resources.bonds.<key>.admInf`
  - Inferiority/Mistrust: `system.resources.bonds.<key>.loyMis`
  - Affection/Hatred: `system.resources.bonds.<key>.affHat`
  - Strength: `system.resources.bonds.<key>.strength`

### NPC Specific Attributes

#### NPC Statistics

- Traits [string]: `system.traits.value`
- Species* [string]: `system.species.value`
- Villain [string]: `system.villain.value`
- Phases [number]: `system.phases.value`
- Multipart [string]: `system.multipart.value`
- isElite [true/false]: Used to determine if NPC is Elite.
  - **Note:** isElite only applies if NPC rank is set to `1`  
  - `system.isElite.value`
- isChampion [interger]: Used to determine the NPC rank.
  - `system.isChampion.value`
  - Rank Selection
    - Soldier = `1`
    - Champion (2) = `2`
    - Champion (3) = `2`
    - Champion (X) = `X`
- isCompanion [true/false]: Used to determine if NPC is Companion
  - `system.isCompanion.value`
- useEquipment [true/false]: Used to determine if an NPC can use Equipment.
  - `system.useEquipment.value`

#### Study Roll

- Study [0, 1, 2, 3]: Conditionally renders NPC sheet based on results.
  - `system.study.value`
  - Study Selection
    - Reveal All = `0`
    - 10+ = `1`
    - 13+ = `2`
    - 16+ = `3`