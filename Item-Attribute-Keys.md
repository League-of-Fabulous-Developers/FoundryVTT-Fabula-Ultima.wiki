# Item Attribute Keys

These attribute keys are useful for Active Effects, macros, and anything else that interacts with the Foundry Virtual Tabletop API.

## Items

Determining the item type can be accessed through: `item.type`

(*) - Attributes cannot be edited and are not visible unless automation is turned off in system settings.

> [!WARNING]
> Quality/Opportunity field will be removed at a later patch in favor of creating qualities/opportunities via active effects

> [!WARNING]
> Dual Shield will be removed in a later patch in favor of equipping twin shield in the phantom/aux equipment slot, and equipping two shields in main and off hand respectively.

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
- Cost {number}: `system.cost.value`
- Martial {number}: `system.isMartial.value`
- Dual Shield* {boolean}: `system.isDualShield.value`

### Armor
- Defense {number}: `system.def.value`
- Magical Defense {number}: `system.mdef.value`
- Initiative {number}: `system.init.value`
- Quality* {string}: `system.quality.value`
- Cost {number}: `system.cost.value`
- Martial {boolean}: `system.isMartial.value`

### Accessory
- Defense {number}: `system.def.value`
- Magical Defense {number}: `system.mdef.value`
- Initiative {number} {number}: `system.init.value`
- Quality* {string}: `system.quality.value`
- Cost {number}: `system.cost.value`

### Treasure
- Cost {number}: `system.cost.value`
- Quantity {number}: `system.quantity.value`
- Origin {'treasure', 'material', 'artifact'}: `system.origin.value`

### Spell

> [!NOTE]
> In the future we hope to rework spells to better improve automation, this includes turning mp cost field into an integer, having a dropdown for target field.

- Duration {string}: `system.duration.value`
- Target {string}: `system.target.value`
- Max Target {number}: `system.maxTargets.value`
- Mp Cost* {string}: `system.mpCost.value`
- Opportunity* {string} : `system.opportunity`
- Primary Attribute {'dex', 'ins', 'mig', 'wlp'}: `system.rollInfo.attributes.primary.value`
- Secondary Attribute {'dex', 'ins', 'mig', 'wlp'}: `item.system.rollInfo.attributes.secondary.value`
- Accuracy Bonus {number}: `system.rollInfo.accuracy.value`
- Has Roll? {boolean}: `system.hasRoll.value`
- Has Damage? {boolean}: `system.rollInfo.damage.hasDamage.value`
- Damage Type {'physical', 'air', 'bolt', 'dark', 'earth', 'fire', 'ice', 'light', 'poison', 'untyped'}: `system.rollInfo.damage.type.lue`
- Damage Bonus {number}: `system.rollInfo.damage.value`

### MiscAbility or "Features"
* {string} subtype.value
* {string} summary.value
* {string} description
* {boolean} isFavored.value
* {boolean} showTitleCard.value
* {boolean} isMartial.value
* {string} opportunity
* {UseWeaponDataModel} useWeapon
* {ItemAttributesDataModel} attributes
* {number} accuracy.value
* {Defense} defense
* {DamageDataModel} damage
* {ImprovisedDamageDataModel} impdamage
* {boolean} isBehavior.value
* {number} weight.value
* {boolean} hasClock.value
* {boolean} hasResource.value
* {ProgressDataModel} progress
* {string} source.value
* {UseWeaponDataModel} rollInfo.useWeapon
* {ItemAttributesDataModel} rollInfo.attributes
* {number} rollInfo.accuracy.value
* {DamageDataModel} rollInfo.damage
* {boolean} isOffensive.value
* {boolean} hasRoll.value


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
