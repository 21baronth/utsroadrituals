# Road Rituals · v1.0.1

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Prepare for a trip to unlock 22 temporary buffs. Collect anniversary cakes for seven permanent perks. Press B to check your handbook.

[**PAK**](https://github.com/21baronth/utsroadrituals/releases/download/v1.0.1/UnderTheSand_RoadRituals_Standalone_v1.0.1_1_P.pak) · [**Windows installer**](https://github.com/21baronth/utsroadrituals/releases/download/v1.0.1/utsroadrituals_v1.0.1_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/road-rituals.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## New in 1.0.1

- The compact trip HUD pairs each icon and stat with its individual bonus in mint green. A gold badge shows the number of tunnels left. A red **1** means the effect ends at the next crossing.
- The summary shows how many buffs are active and how many are on their last tunnel. Once all have expired, only the expired count and handbook prompt remain.
- Press **B** for full buff names, requirements and durations. Multiple bonuses for the same stat appear separately because they can expire at different times. Combined bonuses still respect the existing caps.
- Press **Shift+B** to hide or restore the tracker. Your preference survives a restart. Your saves and the balance of all 22 buffs and seven cake perks are unchanged.

## Saving and loading in v1.0.1

Save before quitting. In the garage, your save keeps every **READY** buff. On the road, it keeps active buffs and the number of tunnels left for each one, even before your first crossing. Loading costs no tunnels and leaves expired buffs expired.

You can keep playing an older save. Your cake collection still counts. Versions before v0.9.3 did not record temporary buffs, so you’ll need to earn those again and save with v1.0.1.

Road Rituals stores this progress in optional fields in the game’s `SG_GameSave` Blueprint. Mods that replace that Blueprint may conflict. Saving with Road Rituals removed can discard its fields, so keep a backup before uninstalling.

## Installation

**In-game mod list and patch warnings** · The installer includes the shared menu PAK and an offline repair app in `UnderTheSandREDUX/Content`. If a **PATCH WARNING** appears, choose **Exit & Fix Patches**. The app waits for the game to close, backs up conflicting patches and restores the required ones. Reopen the game after confirmation. With just the [menu PAK](https://21baronth.github.io/utsmods/downloads/UnderTheSand_BaronInstalledMods_40_P.pak), the button opens [Hub repair](https://21baronth.github.io/utsmods/?repair=1#web-install). Choose the game folder and review changes in desktop Chrome or Edge. Keep the original PAK names. Remove the menu PAK and BaronPatchRepair EXE with the last mod. The optional [Spawn Shortcuts PAK](https://21baronth.github.io/utsmods/addons/UnderTheSand_BaronSpawnShortcuts_41_P.pak) adds a guide to the pause menu. Place it in `UnderTheSandREDUX/Content/Paks`.

> **Compatibility warning** · With Kangaroo, patch the cat interactions. With all five, use Combined in place of the cat and Wagon + Kangaroo patches. Keep the separate spare wheel patch. Missing or conflicting patches can affect pickups, returning home or cat interactions.

Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Use one method.

- **Windows installer** · Extract each ZIP to its own folder outside the game and run Install.cmd. Install the mods you want in any order. Each installer adds required patches and backs up obsolete ones offline. Never copy the entire Patches folder.
- **Manual PAK** · Move earlier versions out of UnderTheSandREDUX/Content/Paks. Copy the main PAK and only the matching files below into that folder. Keep their original filenames. [Select your mods to see every required patch](https://21baronth.github.io/utsmods/#patch-finder).
- **Changing mods** · After changing mods by hand, choose Exit & Fix Patches if a warning appears. Repair.cmd is also available in each ZIP. This updates patches without installing the parent mod. Backups go to UnderTheSandREDUX/Content/ModHubBackups. Check the console for warnings before starting the game.

Remove old Energized PAKs. Road Rituals reads the existing cake collection.

## Manual compatibility PAKs

- [Kangaroo + Road Rituals PAK](https://github.com/21baronth/utsroadrituals/releases/download/v1.0.1/UnderTheSand_RoadRituals_Kangaroo_v36.1_36_P.pak) · Preserves cat interactions and preparation buffs. Skip this file if using all five mods.
- [All five · Combined PAK](https://github.com/21baronth/utsroadrituals/releases/download/v1.0.1/UnderTheSand_BaronCombined_v36.1_35_P.pak) · Only for all five current mods. Keep Sierra + UTTAF, Wagon return · UTTAF and the Kangaroo spare wheel patch. Remove the standalone cat and Wagon + Kangaroo patches.

## Combining all five mods

Use UTTAF Beta 17, Sierra 1.1.1, Wagon 0.3.11, Kangaroo 0.5.1 and Road Rituals 1.0.1. Current installers handle the full set automatically. Manual installs require exactly four extra files alongside the five main PAKs.

[Kangaroo spare wheel PAK](https://github.com/21baronth/uttaf/releases/download/v2.0.0-beta17/UnderTheSand_Kangaroo_UTTAF17_Spare_42_P.pak) · [Sierra + UTTAF PAK](https://github.com/21baronth/utssierra/releases/download/v1.1.1/UnderTheSand_Sierra_v1.1.1_UTTAFbeta15_34_P.pak) · [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · [All five · Combined PAK](https://github.com/21baronth/utsroadrituals/releases/download/v1.0.1/UnderTheSand_BaronCombined_v36.1_35_P.pak)

Remove Stock, Sierra104 and the standalone cat and Wagon + Kangaroo patches when using the full set. Other versions or mods that override these files may conflict.

## Preparing for a trip

Pet, feed and water your cat to earn survival bonuses. Eat, drink and sleep before leaving. Top up the fuel, engine oil and radiator water, check your tires, and pack food, water, a spare wheel and repair tools. Completing several related tasks together unlocks mastery bonuses.

Once a buff shows **READY**, it stays ready for that garage visit. For example, if you earn Hearty Breakfast and get hungry again while working on your car, you still leave with the bonus.

Buffs last for a set number of **tunnel crossings**. Take as long as you like to explore. The garage tracker counts prepared buffs, the departure summary shows how many activated, and the compact road HUD shows the stat, individual effect and remaining crossings.

## Temporary buffs

The tables show **base duration in tunnels**. With [The Long Haul](#sweet-rewards), add one crossing to every duration.

[Companionship](#companionship) · [Personal care](#personal-care) · [Vehicle](#vehicle) · [Supplies](#supplies) · [Mastery](#mastery)

### Companionship

| Buff | How to earn it | Effect | Tunnels |
|---|---|---|---:|
| Purr Therapy | Pet the cat | 15% less fatigue buildup | 3 |
| Good Caretaker | Feed the cat | 15% less hunger buildup | 3 |
| Happy Cat | Give the cat water | 15% less thirst buildup | 3 |
| Peace of Mind | Pet, feed and water the cat | Gain 10 health on departure and raise maximum health to 110 | 5 |
| Responsible Owner | Pet, feed and water the cat | 10% more recovery for health, hunger, thirst and fatigue | 5 |

Completing all three cat actions earns both Peace of Mind and Responsible Owner on top of the three individual buffs.

### Personal care

| Buff | How to earn it | Effect | Tunnels |
|---|---|---|---:|
| Well Rested | Recover sleep in your home bed and finish sleeping | 25% less fatigue buildup | 4 |
| Hearty Breakfast | Eat until your hunger meter reaches at least 95 | 25% less hunger buildup | 3 |
| Hydrated | Drink until your thirst meter reaches at least 95 | 25% less thirst buildup | 3 |
| Energized | Use an energy drink at home or on the road | 50% less fatigue buildup | 3 |
| Home Sweet Home | Return home after crossing at least three tunnels | 20% more food recovery on your next trip | 2 |

You can refresh Energized on the road, even after it expires.

### Vehicle

| Buff | How to earn it | Effect | Tunnels |
|---|---|---|---:|
| Well Lubricated | Fill engine oil to at least 95% | 20% less oil consumption | 3 |
| Running Cool | Fill the radiator to at least 95% | 20% less radiator water consumption | 3 |
| Full Tank | Fill the fuel tank to at least 95% | 10% less fuel consumption | 3 |
| Roadworthy | Keep every wheel body and tire above 90% durability | 20% less wheel and tire wear | 4 |
| Fine Tuned | Bring engine durability above 95% | 5% more forward wheel torque | 3 |
| Preventive Maintenance | Have oil, radiator water and fuel all at 95% or higher together | 15% less wear on tracked parts | 5 |

On foot, the garage checks the nearest vehicle in the home zone. When seated, it checks your current vehicle. Leave in the vehicle you want the bonuses to apply to.

### Supplies

Pack items in locked cargo, your inventory or your hands. Loose items do not count.

| Buff | How to earn it | Effect | Tunnels |
|---|---|---|---:|
| Emergency Supplies | Pack an assembled spare wheel and usable repair tools | Repairs restore 20% more durability on tracked parts | 4 |
| Packed Lunch | Pack three nonempty food items | 15% more food recovery | 3 |
| Water Reserve | Pack a full water container | 10% less thirst buildup | 3 |

### Mastery

| Buff | How to earn it | Effect | Tunnels |
|---|---|---|---:|
| Professional Mechanic | Meet Preventive Maintenance, Roadworthy and Fine Tuned requirements together, with the radiator and attached parts at 95% durability or higher | 10% less mechanical wear | 5 |
| Survivalist | Pack at least one food item, a full water container, an assembled spare wheel and usable repair tools | 10% less fatigue, hunger and thirst buildup | 5 |
| Ready for the Road | Have Well Rested, Hearty Breakfast and Hydrated ready while all three vehicle fluids are at 95% or higher | 5% less fatigue, hunger and thirst buildup and 5% less fuel, oil and radiator water consumption | 5 |

## Sweet Rewards

Collect unique anniversary cakes to unlock permanent perks for the current save. Existing discoveries count automatically. You can keep playing your current character.

| Cakes found | Perk | Effect |
|---:|---|---|
| 1 | Sweet Tooth | 5% more food recovery |
| 3 | Sugar Rush | 5% less fatigue buildup |
| 6 | Acquired Taste | 5% less hunger buildup |
| 9 | Desert Survivor | 5% less thirst buildup |
| 12 | Grease Monkey | 5% less wear on tracked vehicle components |
| 15 | Economical Driver | 5% less fuel consumption |
| 21 | The Long Haul | One extra tunnel crossing for every temporary buff |

Finding a cake brings up a short notification with your next milestone or the perk you just earned. To check your collection at any time, open the handbook and press **Left** once from **All**.

## Maximum combined bonuses

These totals show what you can get with all 22 buffs active and all seven perks unlocked. The game applies your character background first. Compatible Road Rituals bonuses add together, with a 60% cap on each survival drain.

| Attribute | Maximum combined effect |
|---|---|
| Fatigue, hunger and thirst buildup | 60% less each |
| Fuel consumption | 20% less |
| Engine oil and radiator water consumption | 25% less each |
| Mechanical component wear | 30% less |
| Wheel and tire wear | 50% less |
| Forward wheel torque | 5% more |
| Durability restored by repairs | 20% more |
| Food recovery | 50% more |
| General recovery | 10% more |
| Maximum health | 110 HP |
| Temporary buff duration | One extra tunnel crossing |

The 50% food recovery total already includes Responsible Owner. The 50% reduction in wheel and tire wear already includes the mechanical wear bonuses.

## How bonuses carry over

- Once a garage buff shows **READY**, it stays earned for that visit, even if a meter drops or you use up supplies.
- Prepared buffs activate on departure. Crossing tunnels uses up their duration. Time spent exploring and loading a new biome do not shorten it.
- Refreshing a buff restores its duration. Returning home or dying clears trip buffs. Loading a save restores the buffs you had when you saved.
- Permanent perks stay with the save where you found the cakes. Duplicate cakes do not count.
- Unlocking The Long Haul adds a crossing to prepared and active buffs immediately. It also extends future buffs. Expired buffs stay expired.

## Handbook controls

| Key | Action |
|---|---|
| Shift+B | Hide or show the tracker |
| B | Open or close the handbook |
| Left / Right or U / I | Switch categories |
| Up / Down or J / K | Browse entries |

The handbook shows requirements, effects and durations. The game keeps running while you browse, so park before opening it on the road.

## Testing and rollback

Isolated tests covered garage preparation, crossing tunnels, returning home, reloading saves and displaying active and expired buffs.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- `UnderTheSand_RoadRituals_Standalone_v1.0.1_1_P.pak` · `242a087193794e8b73d355487bca7ba34e60dd0315cce4bb2a28d655f7c82e6e`
- `utsroadrituals_v1.0.1_Installer.zip` · `d8882e3dec620a6e0c273efa95f233d96509b998f2301d5a50b97a580f2244e4`
- `UnderTheSand_RoadRituals_Kangaroo_v36.1_36_P.pak` · `65152b63389375fc24ca40dab5b434000a8f55279bb80e3acd0884e5688d9f1c`
- `UnderTheSand_BaronCombined_v36.1_35_P.pak` · `54f835fab410074c3ef94a1732c20602977e775be56d788b42dd425c7da35ee8`

## Credits

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex (GPT-6). Third-party model and texture rights remain with their owners.
