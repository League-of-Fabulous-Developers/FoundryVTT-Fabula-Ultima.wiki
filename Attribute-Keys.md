These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

### Characters and NPCs

Both Characters, Companions, NPCs share similar data structures.

Determining the actor type can be accessed through: `actor.type`
Determining the item type  can be accessed through: `item.type`

(*) - Attributes cannot be edited and are not visible unless automation is turned off in system settings.

#### General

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
- IP Current: `system.resources.hp.value`
- IP Bonus: `system.resources.ip.bonus`
- Initiative Bonus: `system.derived.init.bonus`
- Defense Bonus: `system.derived.def.bonus`
- Magic Defense Bonus: `system.derived.mdef.bonus`
- Fabula Points: `system.resources.fp.value`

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
- Fire: `system.status.affinities.fire`
- Ice: `system.status.affinities.ice`
- Light: `system.status.affinities.light`
- Ice: `system.status.affinities.poison`

#### Affinity Types
- Vulnurable = `-1`
- Normal = `0`
- Resistance = `1`
- Immunity = `2`
- Absorption = `3`
- Repulsion = `4`

#### Editing Affinities
- (Global) Base affinities: `system.affinities.<key>.base`
- Current affinities*: `system.affinities.<key>.current`
- Modifier: `system.resource.affinities.<key>.bonus`

Editing current affinities with active effects
Attribute Key: `system.resource.affinities.<key>.bonus`
Under `Change Mode`select `Override`
Change `Effect Value` with the following affinity type value.

#### Attributes

#### Additional Stats

#### Flags

