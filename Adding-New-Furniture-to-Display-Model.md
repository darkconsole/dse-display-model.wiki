_**(this document is a work in progress mostly while im bored at work)**_

***
***
***

Things not covered by this guide that you will need to already know about before starting:

* How to make your own animations.
* How to add your animations to FNIS.
* How to make your own meshes and textures.
* The basics of working with xEdit.

Armed with a working NIF file for the furniture's 3D model, and a working animation that pairs with it, these are the steps needed to add a simple furniture with a single pose.



# 0) Decide on your naming.

Honestly this is more important than you probably think it is. Here is an Example. 

* We want to make a Display Model Expansion Pack and we're calling it `Cark's Display Model Expansion Pack`

* Your name is `carkdonsole`

* You are calling your device `The Spazinator`

* It is then suggested you name the NIF file `models\cark-dmpack1\Spazinator01.nif`

* With all your custom textures being in `textures\cark-dmpack1`

* And your ESP would be called `cark-dmpack1.esp`

* And your Animation Event (the thing you `player.sae` to test) would be `cark-dm-spazinator01-a1`

* And your `DeviceID` would be `Cark-Spazinator01`

> `cark-` is called a "Vendor Prefix" it uniquely identifies you as a mod authour. You should try and pick something short but unique to you in the community.

> Example: My vendor prefix for Special Edition is `dse-`, which means you should never be using it, or I will come to your house and poop on your doorstep.



# 1) Get your animation into FNIS.

The line in your `FNIS_cark-dmpack1_List.txt` would look something like this.

    b -md,AVIbHeadTrackSpine,AVbHumanoidFootIKDisable cark-dm-spazinator01-A1 poses\Cark-Spazinator01-A1.hkx

This will allow the character's head to track people as they walk by while keeping their spine locked in place as well as prevent their feet from trying to "find" the ground. It can be tested by doing `player.sae cark-dm-Spazinator01-a1` 



# 2) Create the Idle Animation (IDLE)

1) In `dse-display-model.esp` find the Idle Animation called `dse_dm_IdleTPose`, right click, `Copy as new record...`, name it `cark_dm_IdleSpazinator01A1`, select `cark-dmpack1.esp` and accept. Your ESP should now have a new entry that is a duplicate of my template. 

2) Find your `cark_dm_Spazinator01A1` and edit the `ENAM - Animation Event` which currently says `dse-dm-tpose` to say `cark-dm-spazinator01-a1` - the name of the animation event in your FNIS.



# 3) Create the Package (PACK) that points to the IDLE

1) In `dse-display-model.esp` find the Package `dse_dm_PkgIdleTPose`, right click, `Copy as new record...`, name it `cark_dm_PkgIdleSpazinator01A1`, select `cark-dmpack1.esp` and accept.

2) Find your `cark_dm_PkgIdleSpazinator01A1` and edit the `IDLA - Animations` `Animation #0` which currently says `dse_dm_IdleTPose` to point to your `cark_dm_Spazinator01A1`

# 4) Create the Activator (ACTI) that references your Device ID

This is the object which will be placed in the game world and able to be clicked to interact with the furniture. If you do not know what your `DeviceID` refer back to Step 0 of this guide. Until now you have not used it, but at this point you need to pick it and you need to stick with it.

1) In `dse-display-model.esp` find the Activator `dse_dm_FurnTest01`, right click, `Copy as new record...`, name it `cark_dm_FurnSpazinator01`, select `cark-dmpack1.esp` and accept.

2) Find your `cark_dm_FurnSpazinator01` and make the following Edits:
* `VMAD / Scripts / Script / dse_dm_ActiPlaceableBase / Property / Device ID` change the value which currently says `DSE-Test01` to say `Cark-Spazinator01` - your DeviceID.
* `FULL - Name` change the value which currently says `Test Furniture` to say `The Spazinator` - the proper name of your device.
* `Model / MODL - Model FileName` change the value which currently says `dse-display-model\test.nif` to say `cark-dmpack1\Spazinator01.nif` - the path to the 3D model.

# 5) Create the Static (STAT) "Move Ghost"

1) In `dse-display-model.esp` find the Static `dse_dm_GhostTest01`, right click, `Copy as new record...`, name it `cark_dm_GhostSpazinator01`, select `cark-dmpack1.esp` and accept.

2) Find your `cark_dm_GhostSpazinator01` and change the `MODL - Model FileName` which currently says `dse-display-model\test.nif` to say `cark-dmpack1\Spazinator01.nif` - the path to the 3D model.

NOTE: Ideally you would make a copy of your 3D model with no (real) textures, fewer polygons, fewer shapes, and no collision. When you move official Display Model furniture around you notice you get a more simple white ghosty version, all it needs to do is give you a rough idea of where the object is going to be and the space it is going to use. You can find the official ones in the `meshes\dse-display-model\Ghosts` directory to see how I do that. If you do make a ghost model remember to update the `MODL - Model FileName` to point to it.

# 6) Create the Misc Item (MISC) "Inventory Item" that references your DeviceID

1) In `dse-display-model.esp` find the Static `dse_dm_ItemTest01`, right click, `Copy as new record...`, name it `cark_dm_ItemSpazinator01`, select `cark-dmpack1.esp` and accept.

2) Find your `cark_dm_ItemSpazinator01` and make the following edits:
* `VMAD / Scripts / Script / dse_dm_ItemPlaceableBase / Property / Device ID` change the value which currently says `DSE-Test01` to say `Cark-Spazinator01` - your DeviceID.
* `FULL - Name` change the value which currently says `DM3 | Test Furniture` to say `The Spazinator` - the proper name of your device, as it should be listed at the Forge. All the official Display Model Furniture have the prefix `DM3 | ` so that they appear together - it is acceptable for you to also prefix them `DM3 | ` or use your own prefix if you want.

# 7) Create your Constructable Object (COBJ) so it can be built at the forge.

;; todo

# 8) Create your JSON file tying it all together.

;; todo



