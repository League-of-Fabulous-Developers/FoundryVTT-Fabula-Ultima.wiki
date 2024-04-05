# Getting Started

**Note:** If you are coming from the legacy version of the system, you can follow the [World Migration Tutorial](Migration-Tutorial.md).

Welcome to ProjectFU! In this guide, we will go through the ins and outs of the system.

## Performing a Group Check

https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/c0ff6916-eebe-4876-b17f-a732d0247691

1. The leader initiates a "Group Check."
2. A dialog menu will appear where you input the required rolls and Difficulty Level.
3. A new chat message will show up; supporting characters will press the "Support Group Check" Button.
4. A new dialog menu will pop up, where you can apply your bond with the leader, the highest bond with the leader gets to add that bond to the total for free!
5. When all the supporting rolls are finished, the leader clicks "Roll Group Check" to initiate the leader's roll.

## Setting up a Combat Encounter

**Note:** To use the experimental combat initiative tracker go to game settings and enable [Enable Experimental Combat Tracker] setting.

1. Follow the previous steps, except you will shift+click "Group Check."
2. Compare the total result to the higher opponent's initiative score to determine which side wins initiative.
3. In the scene canvas, select all actors you want to add to the encounter, right-click them, and select the "Toggle Combat State" icon.
4. In the "Combat Encounters" sidebar, press "Begin Combat"; you'll be prompted with a dialog to select which faction won the initiative.

## Applying Damage

To apply damage to a character, first roll an attack or spell. Then, hover over the damage button in the chat message and click it. Before applying the damage, make sure to select the token and hold down the necessary modifier keys to choose the type of damage you want to apply.

## Damage/Heal Commands

https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/57fb5d00-c4c5-4964-9ff6-bd1d207eb175

To add Damage or Restoration effects, use the following syntax: '@DMG[numeric affinity]' or '@HEAL[numeric hp/mp/ip]'.

These effects can be drag and dropped either into your character sheet or your token in the scene canvas.

## Creating Clocks

https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/70b201ff-c9a0-46b4-9a1d-191aac3b9b67

![Clock Icon](https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/ceb852b0-181e-4cee-8d02-5be195cfb9df)

In both the character and NPC actor sheets, you can add clocks.

1. Create a **new** item. Currently, the following items have clocks built into them (**miscAbility, zeroPower, rule**).

2. You will tick the **clock icon**; tick it, and new options will appear, allowing you to change attributes of the clock.

3. A mini clock will appear in the item row. If you want a larger one that will appear in the Stats menu, you can **favorite** the item.

4. Left-click a section of the clock to advance, and right-click to reset the clock.

## Behavior Roll Mechanic

The behavior roll mechanic is a system based on the random targeting ruleset found in the Core Rulebook on page 297.

### Enabling Behavior Roll

To enable the behavior roll feature, follow these steps:

1. **Navigate to Configure Settings**.
2. Under "Manage Behavior Roll," tick "Enable Behavior Roll?"

#### Setting Up

Here's how to set up the behavior roll:

1. Provide an input for "Total Party Members" to determine the number of players in the party for target priority.
2. In the NPC Sheet, a new Behavior tab will appear.
   - Create new behaviors or toggle them to make them inactive.
   - **Active Behaviors**: Items added to the behavior roll.
   - **Inactive Behaviors**: Removed from the behavior roll.
   - **Weight**: Higher numbers increase the likelihood of selecting this behavior.

3. Adding Items to Behavior Roll

![Add to Behavior Roll](https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/086566b9-baf0-481a-bc86-d299d34c6361)

4. Triggering the Behavior Roll

![Trigger Behavior Roll](https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/f3c4ccb1-c301-4704-8d30-0ea89cd5d266)

#### Usage

After setting up, follow these steps to use the behavior roll:

1. In the chat messages tab, a randomly selected behavior and a target priority will appear.
2. You can categorize your party into numbers to determine who gets targeted.

![Example Chat Message](https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/a15da73b-3b57-413c-8e9f-76e32b74c7cb)

## Performing a Study Roll

https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/c095f87b-0796-45a9-ac04-927a3f36f33d

![alt text](Foundry_Virtual_Tabletop_T259MavmOH.jpg)

- **Player**
  - 1a. In the character sheet, shift+clicks the Study Action button to prompt the study check dialog.
  - 1b. They select the requested modifiers in the dialog box, typically an [INS + INS] Open Check.
  - 1c. The Total Result will appear which you will be inputting into the text input field.
- **NPC**
  - 2a. In the NPC sheet, click the magnifier icon.
  - 2b. Insert the results from step 1c.
  - 2c. A new journal entry will appear which will display all the necessary information from the studied NPC.
- **[New]:** In the new Combat HUD, players can now double click the portrait to open the studied npc's journal entry.
