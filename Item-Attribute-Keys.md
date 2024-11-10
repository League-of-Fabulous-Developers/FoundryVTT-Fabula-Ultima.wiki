# Item Attribute Keys

These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

## Items

Determining the item type can be accessed through: `item.type`

(*) - Attributes cannot be edited and are not visible unless automation is turned off in system settings.

> [!WARNING]
> Quality field will be removed at a later patch in favor of creating qualities via active effects

## Agnostic Items
Description {string}: `system.description`
HR0 {boolean}: `system.rollInfo.useWeapon.hrZero.value`
Favorite {boolean}: `system.isFavored.value`
Show Title Card {boolean}: `system.showTitleCard.value`
Summary {string}: `system.summary.value`
Source {string}: `system.source.value`

### Weapon
- Category {'arcane', 'bow', 'brawling', 'dagger', 'firearm', 'flail', 'heavy', 'spear', 'sword', 'thrown', 'custom'}: `system.category.value`
- Hand {'one-handed', 'two-handed'}: `system.hands.value`
- Type {'melee', 'ranged'}: `system.type.value`
- Quality {string}: `system.quality.value`
- Cost {number}: `system.cost.value`
- Primary Attribute {'dex', 'ins', 'mig', 'wlp'}: `system.attributes.primary.value`
- Secondary Attribute {'dex', 'ins', 'mig', 'wlp'}: `system.attributes.secondary.value`
- Accuracy Bonus {number}: `system.accuracy.value`
- Target DEF/MDEF {'def', 'mdef'}:  `system.defense`
- Damage Type {'physical', 'air', 'bolt', 'dark', 'earth', 'fire', 'ice', 'light', 'poison', 'untyped'}: `system.damageType.value`
- Damage Bonus {number}: `system.damage.value`
- Martial {boolean}: `system.isMartial.value`

### Shield
- Defense {number}: `system.def.value`
- Magical Defense {number}: `system.mdef.value`
- Initiative {number}: `system.init.value`
- Quality* {string}: `system.quality.value`
- Coste {number}: `system.cost.value`
- Martiale {number}: `system.isMartial.value`

> [!WARNING]
> Dual Shield will be removed in a later patch in favor of equipping twin shield in the phantom/aux equipment slot, and equipping two shields in main and off hand respectively.

- Dual Shield* {boolean}: `system.isDualShield.value`

### Armor
- Primary Attribute: `system.attributes.primary.value`
- Defense: `system.def.value`
- Secondary Attribute: `system.attributes.secondary.value`
- Magical Defense: `system.mdef.value`
- Initiative: `system.init.value`
- Quality: `system.quality.value`
- Cost: `system.cost.value`
- Martial: `system.isMartial.value`

### Accessory
- Defense: `system.def.value`
- Magical Defense: `system.mdef.value`
- Initiative: `system.init.value`
- Quality: `system.quality.value`
- Cost: `system.cost.value`

### Treasure
- Cost: `system.cost.value`
- Quantity: `system.quantity.value`
- Origin: `system.origin.value`

### Spell

- Duration: `system.duration.value`
- Target: `system.target.value`
- Max Target: `system.maxTargets.value`
- Mp Cost: `system.mpCost.value`
- Opportunity: `system.opportunity`
- Primary Attribute: `system.rollInfo.attributes.primary.value`
- Secondary Attribute: `item.system.rollInfo.attributes.secondary.value`
- Accuracy Bonus: `system.rollInfo.accuracy.value`
- Has Roll?: `system.hasRoll.value`
- Has Damage?: `system.rollInfo.damage.hasDamage.value`
- Damage Type: `system.rollInfo.damage.type.value`
- Damage Bonus: `system.rollInfo.damage.value`

### MiscAbility or "Features"

## Character Specific Items

### Consumable

### Class

### Skill

### Heroic

### Ritual

### Project

### Zero Power

## NPC Specific Items

### Basic

### Behavior

### Rule
