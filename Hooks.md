# FUHooks

## Damage

- projectfu.damage.beforeApply
    - (data: BeforeApplyHookData) => void
    - `baseDamageInfo`, `extraDamageInfo`, and `clickModifiers` will be the primary data to modify to affect damage
    - `baseDamageInfo` is the basic data that comes from the damage entry
    - `extraDamageInfo` is the data that comes from the damage customizer dialog
    - `clickModifiers` are keyboard modifiers that are applied when clicking on the UI
    - even if the call path triggering the hook may not have used optional data, you can inject/modify values as if they had
    - `sourceItemId` is useful to find the damage source. This could be the ID of an item belonging to an actor or the ID of an actor itself
        - e.g. `game.actors.filter(a => a.id == "sourceItemId" || a.items.get("sourceItemId"))`

- projectfu.damage.applyTarget
    - (data: ApplyTargetHookData) => void
    - refer to the above projectfu.damage.beforeApply for comments on the same fields
    - `actor` is the target of the damage (should have named it accordingly >.>)
    - `overrides` values attempt to bypass parts of damage calculation
    - `overrides.affinity` should override the affinity calculations in the damage formula and should also affect the messages shown
    - `overrides.total` simply replaces the end result value of damage dealt

## PrepareData

- projectfu.actor.dataPrepared
    - (actor: FUActor) => void

- projectfu.item.dataPrepared
    - (item: FUItem) => void

## Rolls

- studyRoll
    - (actor: FUActor, journalEntry: JournalEntry) => void
    - Callback after a study roll is completed

# Typedefs

Nullability is not accurately captured here
```
/**
 * @typedef BeforeApplyHookData
 * @prop {Event | null} event  // <- a regular HTML event
 * @prop {FUActor[]} targets
 * @prop {string | null} sourceItemId
 * @prop {string | null} sourceName
 * @prop {BaseDamageInfo} baseDamageInfo
 * @prop {ExtraDamageInfo} extraDamageInfo
 * @prop {ClickModifiers | null} clickModifiers
 */
 
/**
 * @typedef ApplyTargetHookData
 * @prop {FUActor} actor
 * @prop {string | null} sourceItemId
 * @prop {string | null} sourceName
 * @prop {DamageType} damageType
 * @prop {number} total
 * @prop {ExtraDamageInfo} extraDamageInfo
 * @prop {ClickModifiers | null} clickModifiers
 * @prop {ApplyTargetOverrides} overrides
 */
 
/**
 * @typedef {"untyped" | "physical" | "air" | "bolt" | "dark" | "earth" | "fire" | "ice" | "light" | "poison"} DamageType
 */

 /**
 * @typedef BaseDamageInfo
 * @prop {number} total
 * @prop {DamageType} type
 * @prop {number} modifierTotal
 */

/**
 * @typedef ExtraDamageInfo
 * @prop {DamageType} damageType
 * @prop {number} damageBonus
 * @prop {number} extraDamage
 * @prop {DamageType} extraDamageType
 * @prop {boolean} hrZero
 * @prop {boolean} ignoreVulnerable
 * @prop {boolean} ignoreResistance
 * @prop {boolean} ignoreImmunities
 * @prop {boolean} ignoreAbsorption
 * @prop {FUActor[]} targets
 */

 /**
 * @typedef ClickModifiers
 * @prop {boolean} alt
 * @prop {boolean} ctrl
 * @prop {boolean} shift
 */
 
/**
 * @typedef ApplyTargetOverrides
 * @prop {number | null} affinity
 * @prop {number | null} total
 */
```
