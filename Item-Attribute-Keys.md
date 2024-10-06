# Item Attribute Keys

These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

## Items

Determining the item type can be accessed through: `item.type`

(*) - Attributes cannot be edited and are not visible unless automation is turned off in system settings.

## Agnostic Items
Description: `system.description`
HR0: `system.rollInfo.useWeapon.hrZero.value`
Favorite: `system.isFavored.value`
Show Title Card: `system.showTitleCard.value`
Summary: `system.summary.value`
Source: `system.source.value`

### Weapon
- Category: `system.category.value`
- Hand: `system.hands.value`
- Type: `system.type.value`
- Quality: `system.quality.value`
- Cost: `system.cost.value`
- Primary Attribute: `system.attributes.primary.value`
- Secondary Attribute: `system.attributes.secondary.value`
- Accuracy Bonus: `system.accuracy.value`
- Target DEF/MDEF:  `system.defense` Value `def` | `mdef`
- Damage Type: `system.damageType.value`
- Damage Bonus: `system.damage.value`
- Martial: `system.isMartial.value`

### Shield
- Defense: `system.def.value`
- Magical Defense: `system.mdef.value`
- Initiative: `system.init.value`
- Quality: `system.quality.value`
- Cost: `system.cost.value`
- Martial: `system.isMartial.value`
- Dual Shield: `system.isDualShield.value`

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
- Target DEF/MDEF:  `system.defense` Value `def` | `mdef`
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
