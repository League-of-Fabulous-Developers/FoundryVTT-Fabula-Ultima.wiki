We provide support for clickable commands in the descriptions of items, which are often then posted as chat messages.

## Inputs

- The `amount` and `modifier` variable in `DMG`, `GAIN` and `LOSS` supports both an number and the usage of [expressions](Expressions).
- The `resource` variable supports `hp`, `mp`, `ip`, `zenit`, `fp`.
- The `category` variable supports `all`, `attack`, `skill`, `spell`
- The `type` variable supports `fire`, `ice`, `earth`, `bolt`, `air`, `dark`, `light`, `poison`, `untyped`.
- The `first` and `second` variable supports `mig`, `dex`, `ins`, `wlp`.
- The `dl` variable refers to the difficulty level.
- The `affType` variable supports `resistance`, `vulnerability`, `immunity`, `absorption`.

## Commands

- `@DMG[amount type]`: Applies damage to an actor. 
- `@GAIN[amount resource]`: Applies a resource gain to an actor.
- `@LOSS[amount resource]`: Applies a resource loss to an actor.
- `@CHECK[first second (modifier) dl]`: Rolls an attribute check on an actor, with an optional modifier inside parenthesis, and optional difficulty level.
- `@TYPE[damage category type priority|normal]`: Applies an effect on an actor that adds a damage type override to one of the given categories. (The last argument is optional)
- `@TYPE[affinity type affType]`: Applies an effect that modifies an affinity of an actor.
- `@EFFECT[uuid|status|base64]`: Applies an effect to an actor.
- `@WEAPON[type]`: Applies an effect to an equipped weapon that changes its damage type.

_Note that the usage of `|` in the above is just to illustrate the options for an argument, and is not to be confused with the labeling syntax below._

### Optional

- **Label**: A custom label defined like so: `@INLINE[...]{Free Hug}`
- **Traits**: A list of traits, defined like so: `@INLINE[...|cool,non-lethal|]`

### Examples

- `@DMG[15 fire]`
- `@GAIN[30 hp]`
- `@LOSS[10 mp]`
- `@CHECK[mig dex]`, `@CHECK[ins wlp 13]`, `@CHECK[ins wlp (2) 10]`
- `@TYPE[damage all fire]`
- `@TYPE[affinity ice normal]`
- `@EFFECT[weak]`
- `@EFFECT[Compendium.projectfu.skills.Cc1391vhlS1yIMrI]`
- `@WEAPON[fire]`