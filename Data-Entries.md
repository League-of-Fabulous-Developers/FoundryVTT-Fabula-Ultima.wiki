In this page we will cover how to add/update data entries in the system compendiums as well as the style guidelines for them.

# Editing

So when first cloning the project, 
1. Run `npm run pack` (making sure Foundry is closed).
- Alternatively, you can edit the JSON files inside projectfu\src\packs and commit said changes. (Could probably pack to see what the changes look like).
2. From here you can edit the compendium items in Foundry.
3. After making changes close foundry, and run `npm run unpack`
4. Commit as usual.
5. For consequent edits, you can keep invoking `npp rum pack`.

_Note that the github workflow automates packing on release._
