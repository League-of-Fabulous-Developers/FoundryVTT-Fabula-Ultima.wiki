# Attribute Keys

These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

You can also visit our [Active Effect Google Sheet](https://docs.google.com/spreadsheets/d/1uNgG9rzaOUVfwUasznqKRYiVsMUpmfysoYFkXQWwTyg/edit#gid=0) for pre-made active effects.

## Characters and NPCs

Determining the actor type can be accessed through: `actor.type`

Both Characters, Companions, NPCs share similar data structures.

### Actor Attributes

#### Main Stat Attributes

- Replace `<key>` with one of the following: `dex, ins, mig, wlp`
  - Base: `system.attributes.<key>.base`
  - Current: `system.attributes.<key>.current`

Example: Improve/Reduce Attribute

- Attribute Key: `system.attributes.<key>`
- Choose `Custom` under `Change Mode`
- Change `Effect Value` to `upgrade` | `downgrade`

#### Resource Attributes

- Level: `system.level.value`
- HP Current: `system.resources.hp.value`
- HP Bonus: `system.resources.hp.bonus`
- HP Max: `system.resources.hp.max`
- MP Current: `system.resources.mp.value`
- MP Bonus: `system.resources.mp.bonus`
- MP Max: `system.resources.mp.max`
- IP Current: `system.resources.ip.value`
- IP Bonus: `system.resources.ip.bonus`
- IP Max: `system.resources.ip.max`
- Fabula Points: `system.resources.fp.value`
- Resource Points Name 1: `system.resources.rp1.name`
- Resource Points Value 1: `system.resources.rp1.value`
- Resource Points Name 2: `system.resources.rp2.name`
- Resource Points Value 2: `system.resources.rp2.value`
- Resource Points Name 3: `system.resources.rp3.name`
- Resource Points Value 3: `system.resources.rp3.value`

#### Derived Stats

- Initiative Value: `system.derived.init.value`
- Initiative Bonus: `system.derived.init.bonus`
- Defense Bonus: `system.derived.def.bonus`
- Magic Defense Bonus: `system.derived.mdef.bonus`

Example: Increase Defense/Magic Defense by X

- Attribute Key: `system.derived.<key>.bonus`
- Choose `Upgrade` under `Change Mode`
- Change `Effect Value` to `2` for +2 bonus DEF

Example: Improve/Reduce Defense/Magic Defense to X

- Attribute Key: `system.derived.<key>.value`
- Choose `Upgrade` under `Change Mode` | `Downgrade` under `Change Mode`
- Change `Effect Value` to `12` for 12 DEF | `Effect Value` to `4` for 4 DEF

#### Affinity

- Physical: `system.affinities.physical`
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

#### Example: Editing Affinities

- (Global) Base affinities: `system.affinities.<key>.base`
- Current affinities: `system.affinities.<key>.current`

To override the current affinity with active effects:

- Attribute Key: `system.affinities.<key>.current`
- Choose `Override` under `Change Mode`
- Adjust `Effect Value` to the desired affinity type value.

Example: Apply Vulnerability

- Attribute Key: `system.affinities.<key>`
- Choose `Custom` under `Change Mode`
- Change `Effect Value` to `downgrade`

Example: Grant Resistance

- Attribute Key: `system.affinities.<key>`
- Choose `Custom` under `Change Mode`
- Change `Effect Value` to `upgrade`

Example: Grant Immunity/Absorption

- Attribute Key: `system.affinities.<key>.current`
- Choose `Upgrade` under `Change Mode`
- Change `Effect Value` to `2` for Immunity | `3` for Absorption

#### Status Effect Immunities (Available in V2.4.0+)

- Attribute Key: `system.immunities.<key>.base`

#### Immunity Types

- slow | dazed | weak | shaken | enraged | poisoned

Example: Grant Status Effect Immunity

- Attribute Key: `system.immunities.<key>.base`
- Choose `Override` under `Change Mode`
- Change `Effect Value` to `true`


Replace <key> the the following:

Change Mode: Override
Effect Value: true 


#### Global Accuracy Bonuses

- Accuracy Check: `system.bonuses.accuracy.accuracyCheck`
- Magic Check: `system.bonuses.accuracy.magicCheck`
- Opposed Check: `system.bonuses.accuracy.opposedCheck`
- Open Check: `system.bonuses.accuracy.openCheck`

##### Melee Bonuses

- Arcane: `system.bonuses.accuracy.arcane`
- Brawling: `system.bonuses.accuracy.brawling`
- Dagger: `system.bonuses.accuracy.dagger`
- Flail: `system.bonuses.accuracy.flail`
- Heavy: `system.bonuses.accuracy.heavy`
- Spear: `system.bonuses.accuracy.spear`
- Sword: `system.bonuses.accuracy.sword`

##### Ranged Bonuses

- Bow: `system.bonuses.accuracy.bow`
- Firearm: `system.bonuses.accuracy.firearm`
- Thrown: `system.bonuses.accuracy.thrown`

#### Global Damage Bonuses

- Melee: `system.bonuses.damage.melee`
- Ranged: `system.bonuses.damage.ranged`
- Spell: `system.bonuses.damage.spell`

#### Weapon Damage Bonuses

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

#### Example: Granting "Ranged Weapon Mastery"

This skill provides an SL bonus to all **range** weapons.
When creating a skill, you can set an active effect for it.
This is how you'd create the following active effect.
![image](https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/5d344de6-c041-4441-993f-942018245e01)
As you can see here, `@system.level.value` represents the skill's level.

[Note]: Arithmetic Operations are now supported. Example: `@system.level.value + 5` or `2 + (@system.level.value * 2)`

### Character Specific Attributes

#### Character Statistics

- Current Zenit: `resources.zenit.value`
- Current Experience: `system.resources.exp.value`
- Identity: `system.resources.identity.name`
- Pronouns: `system.resources.pronouns.name`
- Theme: `system.resources.theme.name`
- Origin: `system.resources.origin.name`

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
