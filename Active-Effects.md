Active effects are used in Foundry to customize both actors and items, allowing for automating things such as adding bonuses, changing properties and much more. Our system extends Foundry's base Active Effect class, mainly through the usage of its custom `ActiveEffectDataModel` it which contains various properties used by our automation. Let's go over them in terms of importance.

## Rules

![image](https://github.com/user-attachments/assets/551c9046-d723-47de-a4a4-817f9ed24139)

This tab includes advanced features such as progress tracks (clocks, resources, etc).

### Clocks

1. `Toggle Clock`: Enables or disables the use of a clock for this active effect.  
2. `Identifier`: A unique ID for the clock, used for automation. It’s highly recommended to use lowercase letters, replace spaces with hyphens (`-`), and avoid using special characters.  
3. `Name`: The display name of the clock, shown in the UI.  
4. `Current`: The current value or progress of the clock.  
5. `Step`: The amount by which the clock increments or decrements when advanced.  
6. `Max`: The maximum value the clock can reach before it completes
7. `Controls`: The interactive buttons for incrementing/decrementing the clock. You can also click the effect image to send the clock progress to chat.

### Rule Elements

The system introduced a comprehensive automation solution in order to enable the automation of many of the core rulebook classes and skills, which could not be easily expressed (or at all) via active effect changes. We call them Rule Elements, or REs for short. Nowadays many of our compendium entries for classes and skills contain them.

INSERT DIAGRAM SHOWING HOW EVENTS TRIGGER RULE ELEMENTS IN EFFECTS.

Each rule element contains one specific rule trigger, `N` rule predicates and `N` rule actions (which is what actually end up doing something).

#### Rule Triggers

Each rule trigger is tied to one or a few specific events dispatched elsewhere in the system.

#### Rule Predicates

During

#### Rule Actions


## Duration

![image](https://github.com/user-attachments/assets/2bd03310-fbfc-45bd-a6aa-7a21e6c863c3)

This tab is used for managing how long an active effect lasts and under what conditions it expires.

- `Event`: Determines when the effect expires.  
  - Supported value:
    - `endOfTurn`: End of turn
    - `startOfTurn`: Start of turn
    - `endOfRound`: End of round
    - `endOfScene`: End of scene
    - `rest`: On rest
- `Interval`: Indicates how many occurrences of the event must pass before the effect expires.
  - **Example:** Interval of `2` with Event of `End of Turn` means the effect expires at the end of your next turn after it's applied.
- `Tracking`: Defines whose turn is used to track the duration.
  - Supported value:
    - `self`: The affected actor's turn
    - `source`: The source actor's turn

## Predicate

![image](https://github.com/user-attachments/assets/6d22b194-d846-46ff-ac1b-a22bd0360801)

This tab is used to control when an effect becomes active, based on specific conditions or states.

- `Crisis Interaction`: Determines how the effect behaves in relation to a Crisis state.  
  - `active`: The effect is active *only* while in Crisis.  
  - `inactive`: The effect is active *only* while **not** in Crisis.  
  - `none`: The effect is always active, regardless of Crisis state.
