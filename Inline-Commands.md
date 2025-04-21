We provide support for clickable commands in the descriptions of items, which are often then posted as chat messages.

## Inputs

- `amount` and `modifier` (used in `DMG`, `GAIN`, `LOSS`): Accept either a number or an [expression](Expressions)
- `resource`: Supported value: `hp`, `mp`, `ip`, `zenit`, `fp`
- `category`: Supported value: `all`, `attack`, `skill`, `spell`
- `type`: Supported value: `fire`, `ice`, `earth`, `bolt`, `air`, `dark`, `light`, `poison`, `untyped`
- `first` and `second`: Supported value: `mig`, `dex`, `ins`, `wlp`
- `dl`: Refers to the difficulty level
- `affType`: Supported value: `resistance`, `vulnerability`, `immunity`, `absorption`
- `progType`: Supported value:
  - `update`: increment/decrement progress/clock by amount
  - `reset`: resets progress/clock to 0

## Commands

- `@DMG[amount type]`: Applies damage to an actor
- `@GAIN[amount resource]`: Applies a resource gain to an actor
- `@LOSS[amount resource]`: Applies a resource loss to an actor
- `@CHECK[first second (modifier) dl]`: Rolls an attribute check on an actor, with an optional modifier inside parenthesis, and optional difficulty level
- `@TYPE[damage category type priority|normal]`: Applies an effect on an actor that adds a damage type override to one of the given categories. (The last argument is optional)
- `@TYPE[affinity type affType]`: Applies an effect that modifies an affinity of an actor
- `@EFFECT[uuid|status|base64]`: Applies an effect to an actor
- `@WEAPON[type]`: Applies an effect to an equipped weapon that changes its damage type
- `@PROGRESS[uuid progType amount]`: Manipulates an existing resource point
- `@CLOCK[uuid progType amount]`: Manipulates an existing clock

_Note that the usage of `|` in the above is just to illustrate the options for an argument, and is not to be confused with the labeling syntax below._

### Optional

- **Label**: A custom label defined like so: `@INLINE[...]{Free Hug}`
- **Traits**: A list of traits, defined like so: `@INLINE[...|cool,non-lethal|]`

### Examples

- `@DMG[15 fire]`
- `@GAIN[30 hp]`
- `@LOSS[10 mp]`
- `@CHECK[mig dex]`, `@CHECK[ins wlp 13]`, `@CHECK[ins wlp (2) 10]`
- `@TYPE[damage all fire]{Alter All Damage Type (Fire)}`
- `@TYPE[affinity ice immunity]{Air Immunity}`
- `@EFFECT[weak]`
- `@EFFECT[Compendium.projectfu.skills.Cc1391vhlS1yIMrI]{Effect: Breach}`
- `@WEAPON[fire]{Alter Weapon Damage Type (Fire)}`
- `@CLOCK[brainwave-clock update 1]{Advance Brainwave Clock}

## Active Effect Duration

Duration for active effects in inline commands is controlled by the following variables:

- `e` (event): Determines when the effect expires.  
  Supported value:
  - `eot` — End of turn  
  - `sot` — Start of turn  
  - `eor` — End of round  
  - `eos` — End of scene  
  - `rest` — On rest  

- `i` (interval): Indicates how many occurrences of the event must pass before the effect expires.
  Example:
  - `i:2` with `e:eot` means the effect expires at the end of the second turn after it's applied.

- `t` (tracking): Defines whose turn is used to track the duration.
  Supported value:
  - `self` — The affected actor's turn
  - `source` — The source actor's turn

### Example

>**Breach** uses `@EFFECT[uuid e:sot i:1 t:source`].

If you drag and drop the effect from the player's sheet onto a target, the effect will expire at the **start of the source’s next turn**, not the target’s.  
This is because `t:source` means the duration is tracked from the source actor’s turn.