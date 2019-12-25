# Requirements

* Skyrim: Special Edition
* SKSE64 2.0.7+ http://skse.silverlock.org/
* SkyUI SE 5.2+ https://www.nexusmods.com/skyrimspecialedition/mods/12604
* FNIS SE 7.4.5+ https://www.nexusmods.com/skyrimspecialedition/mods/3038
* RaceMenu SE 0.2.4+ https://www.nexusmods.com/skyrimspecialedition/mods/19080
* SexLab Framework SE 1.63 Beta 2+ https://www.loverslab.com/topic/91861-sexlab-framework-se-163-beta-2-april-5-2018/
* SexLab Aroused Redux SSE v29+ https://www.loverslab.com/files/file/5482-sexlab-aroused-redux-sse-version-29/
* UI Extensions 1.2.0+ https://www.nexusmods.com/skyrimspecialedition/mods/17561
* Console Util SSE 1.0.4+ https://www.nexusmods.com/skyrimspecialedition/mods/24858

# Download

* https://drive.google.com/open?id=10fBgfgOZzA9CAmPnLeI8ziNpnmQnH5ZH

# Discuss

* https://discord.gg/DMY7JQS

# Important

* This mod is not doing anything super crazy that will _nuke_ your save but this is a BETA release and it does do strange things. Make a backup of your save so you can go back to having fun if I somehow ruin your life.

* How it works is you craft furniture at the forge. They will be in your MISC inventory. To place them in the world you attempt to EQUIP, NOT DROP them and that will close the menu and place it automatically. Once the object is in the world you can talk to it to get a menu of options you can use.

* Run FNIS after installation.

# Known Issues

* Did you run FNIS?

* Move mode is not as smooth like in Fallout 4. It's a silly thing working in a stupid way. The slower your PC is the more laggy the move mode will be.

* Some devices still have floating bits when there is no NPC in them, like the wood pony has floating cuffs. Those will be updated eventually for moar immersion.

# Changes since Beta 4

* fix putting multiple actors on devices that are only designed to have one with multiple poses.

* when you talk to furniture and say assign npc, the list of slots will now list who is in them if anyone.

* translation support. both them mcm and script messages are translatable via the same json system as soulgem oven 4. not everything has been fully translated yet tho.

* lot of text notifications have been moved to debug messages so they only show in the console not the corner of the screen.

* some anti-merge/anti-esl precautions. you WILL break this mod if you try to merge its esp with another, or eslify it. look at the files in `configs\dse-display-model\devices`. if display model detects an attempt at this it will insult you. don't fkn do it.

* some extra device utility functions that i know i'll want to use but have not yet. things like spawning additional objects around furnitures.

* new furniture: steel sword.

# Changes since Beta 3
<details>
<summary>CLICK TO VIEW DETAILS</summary>
<p>

* NEW DEPENDENCY, CONSOLE UTIL SSE. SEE REQUIREMENTS LIST ABOVE. NOT OPTIONAL.

* Fix for zoning in where actors would take too long to load causing some errors.

* System for attempting to fix actors who somehow managed to get out or got pulled away to auto correct them when you see them. Caused by ActorUtil not being good on SSE.

* Stats in MCM

* Collision layer changed on all devices.

* Stamina based self bondage. Press JUMP to attempt escape.

* Added lots of options to MCM.

* Put AI to sleep during Wait/Sleep menus. There is where ConsoleUtilSSE comes into play because in SSE EnableAI(FALSE) does not work properly.

* Optimised FNIS file.

* Fixed issue #1 reported by patrick.

* Alokzaam's had their poses named.

* Poses can open the actor's mouth.

* Restored Furniture: Mara's Tear (2 poses)

* New Furniture: Pumpkin (4 poses)
</p>
</details>

# Changes since Beta 2
<details>
<summary>CLICK TO VIEW DETAILS</summary>
<p>

* you need to have the Display Model book in your inventory for the crafting patterns to show up at the forge. you can get the book from most weapon/armour dealers in town, like the lady right at the gates of whiterun. The book may also appear as random junk loot. or you can just cheat with the console or AddItemMenu. If this is a save you been playing on, it may take a few in-game days before vendors update their inventory.

* the screen will tint blue while you are in device move or npc select mode. how-ev-er i have noticed some enb's somehow manage to completely neutralize the tint so all you get is like this almost unnoticeable blur around the edges of the screen instead.

* ask sexlab before mounting actors to devices aka "dont bondage children".

* experimental outfit disable dialog option.

* experimental "follow me" dialog option.

* exclusive new devices: The Chill, A Lamp.

* ported new devices: The Chair, Rocking Horse, The Mannequin Men

* "reload device" will also reload the json data now.

* a lot of debug messages that were being printed in the top left corner have been moved to the console.

* cleaned excess nodes from a lot of nifs

* sexlab aroused is temporarily not an optional thing. see the bullet point in the IMPORTANT section above.
</p>
</details>

# Changes since Beta 1
<details>
<summary>CLICK TO VIEW DETAILS</summary>
<p>

* fix unintended breakage when sexlab aroused was not installed

* fix unnecessary check for cbbe morphs

* all current devices now have lower poly ghosts for move mode

* small optimise to furniture placement code

* placeable base script no longer needs dm api bound to property in ck. makes things simpler when i get around to explaining how to add your own furniture to dm later.

</p>
</details>

# Features
<details>
<summary>CLICK TO VIEW DETAILS</summary>
<p>

* Craft bondage furniture at the forge. Place them anywhere in the world.

![](https://i.imgur.com/YYKphkw.gif)

* Move them anywhere. If you are going to move a device more than a few meters it is better that you pick it up and re-drop it in the other room, the game does weird things with occlusion plane. Oldrim Display Model had the same problem.

* Devices which allow head tracking can have their head tracking toggled via dialog with the NPC.

![](https://i.imgur.com/JWr00fL.png)

* Facelighting can be toggled via dialog with the NPC.

![](https://i.imgur.com/05yujVf.png)

* Funitures which support it (the cage only atm) can randomize their poses if you leave them in your house alone long enough.

* NPCs will moan while on devices. Some devices moan more than others.

* NPCs will have their arousals reduced the longer they are on a device, unless they are flagged exhibitionist then it goes up.

</p>
</details>

# Controls
<details>
<summary>CLICK TO VIEW DETAILS</summary>
<p>

Just like my past mods it was designed for gamepad first. Here are how the buttons map so you can translate them in your head to whatever the keyboard buttons are.

![](https://i.imgur.com/uJdzTOO.png)

</p>
</details>

