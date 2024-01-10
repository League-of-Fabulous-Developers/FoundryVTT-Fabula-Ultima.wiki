I recently made a critical change in the latest update for Project FU for FoundryVTT, version 2.1.0. In this release, I changed the package ID from `fabulaultima` to `projectfu`. If you are creating a new world you won't have to worry about this.

**Action Required for Users with Existing Worlds:**
If you have existing worlds created with an older version of the FU system (both Legacy & Main Build [pre-2.1.0]), please note that you will need to take the following steps:

https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/assets/16845165/034b89e7-b31e-4a14-9cec-74fea8852f45

**[NOTE]** Always make sure to back up your world before attempting to make changes!
1. Navigate to the following directory
- Windows
`C:\Users\<username>\AppData\Local\FoundryVTT\Data\worlds\<worldname>\world.json`
- MacOS
`~/Library/Application Support/FoundryVTT/worlds/<worldname>/world.json`
- Linux
`/home/$USER/.local/share/FoundryVTT/Data/worlds/<worldname>/world.json`
2. Edit this file with any text editor.
3. Find the corresponding lines `"system": "fabulaultima",` and replace it with the following `"system": "projectfu",`
4. Save changes
5. Relaunch Foundry VTT

**If you are upgrading from Legacy Build:**
Do note that while most of data would transfer over from Legacy Build to the new Project FU Build, there are a few exceptions.

- Class Benefits
- Weapon hand, type, and category (changed from uppercase to all lowercase)
- NPC Affinities
- And Character Bonds
- NPC consumables has been **removed** and will not be available upon updating

Expect data for the following fields to not transfer over until a migration script is implemented in the late future. You can still access inaccessible data by exporting your Actor/Item Data as a json.

To update to Project FU from Legacy Build you can follow the Sem-Automatic Installation guide:
1. Delete the legacy build from your game systems tab. (Installing new system will automatically overwrite Legacy build)
2. Open the Foundry Setup screen and navigate to the Game Systems tab.
3. Click the "Install System" button.
4. Use the following Manifest URL: `https://github.com/League-of-Fabulous-Developers/FoundryVTT-Fabula-Ultima/releases/latest/download/system.json`
5. Click "Install."
