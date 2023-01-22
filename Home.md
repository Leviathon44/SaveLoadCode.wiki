# Welcome to the SaveLoadCode wiki!
## What does this library do?
This library allows you to save your game in the form of a base64-encoded code. This code can be saved locally, then copied into the library's load function to allow the player to load their game. 

What this means is that players can play the game online, save their progress to a save code, then load and resume that progress on a desktop version of the same game, or vice-versa. This also means that saves can be stored SEPARATELY from the rest of the Quest game, potentially allowing a player to continue their old save even on a new version of the game (provided you, as the author, account for that, but more on that later). Furthermore, loading a save code is typically MUCH faster than loading a traditional Quest 5.8 save, as traditional Quest saves save the ENTIRE game each time (and thus require you to load the entire game each time).

As of v2.0+ of this library, it can even save/load objects that have been created/destroyed mid-game! It does this by tracking what objects have been created/destroyed since the start of the game at time of saving, then creating and destroying the same objects when loading. (See the Limitations section for more info on the limits of this new feature)
## How do I install this library?
### Quest 5.8 Desktop Version
To install this library for the desktop version, do the following:
1. Copy and paste the provided "GameStartScript.txt" into your game's Start script
![GameStartScript Screenshot](https://user-images.githubusercontent.com/101080864/158042758-202bd566-ea39-4733-8f14-cca4afd2f5c7.JPG)
2. Download the _SaveLoadCodeFunctionsLibrary.aslx_ and _SaveLoadJavaCode.js_ files from this repository.
3. Place both files in the same directory as your Quest 5.8 game.
4. In the Quest 5.8 UI, scroll down to the "Advanced" folder and expand it. Inside you should see a "Included Libraries" and "Javascript" folder.
5. Click on the "Javascript" folder and then hit the + in the main interface to add the "SaveLoadJavaCode.js" file to your game.
6. Click on the "Included Libraries" folder, hit the + in the main interface and add the "SaveLoadCodeFunctionsLibrary.aslx" file to your game.
7. If your game already has existing `firsttime` and `otherwise` scripts, those will need to be converted for the library to work properly:
    1. Save your game and open it in code view (or your favorite text editor)
    2. Find and replace all `firsttime {` occurrences with `first_timeSLC("") {`
    3. Find and replace all `otherwise {` occurrences with `other_wiseSLC("") {`
    4. If any of the `first_timeSLC("") {` or `other_wiseSLC("") {` scripts are identical, provide a unique `idString` for the offending functions instead of `""`
8. Finally, save your game again and reload it for the library to take effect.

After the library is installed, to look at and edit the `SaveGameCode` and `LoadGameCode` functions directly, at the bottom left corner of the Quest 5.8 UI is a "Filter" button. Clicking that "Filter" button and selecting "Show Library Elements" will reveal all the functions included in all libraries (including the Core functions that come standard with Quest). Using the searchbar function or scrolling through the "Functions" folder, you will then be able to see the `SaveGameCode` and `LoadGameCode` functions directly, as well as save edittable copies of them for you to edit for your particular game.
### Quest 5.8 Online Editor _(Currently Not Supported)_
Unfortunately, I don't believe the online editor of Quest 5.8 allows for custom javascript (though if I'm wrong, please correct me!), thus you cannot use the java commands that will convert the SaveString to/from Base64, nor the javascript to create the save/load popup windows.

You CAN still copy/paste the `SaveGameCode` and `LoadGameCode` functions, just be sure to remove the custom javascript call from the end of `SaveGameCode`.

Also, you CAN copy/paste the `SaveCheckpoint` and `LoadCheckpoint` functions into the online editor and they should be able to work AS-IS. However, keep in mind that every checkpoint you add will increase the size of the player's save game. 

There is likely SOME way around this, but at this time I have not thought of one. Admittedly, I typically code on the desktop version. If anyone has any solutions, please let me know!
## How do I use it when making my game?
Included in the library are the `SaveGameCode`, `LoadGameCode`, `SaveCheckpoint`, `LoadCheckpoint`, `GetSaveGameCodeDelims`, `GetSaveCheckpointDelims`, `first_timeSLC`, and `other_wiseSLC` functions, as detailed below, AS WELL AS two new Commands: **SaveCode** and **LoadCode**.

When the player types in "SaveCode", it will create a SaveString and present it to the player in a popup to be copied, as described above. Similarly, when the player types in "LoadCode", it will bring up a "Paste your save code" popup prompt for the player to paste their save code, as described above.

If you would like to map the SaveCode functionality to a menu button or verb, then simply call the `SaveGameCode()` function in said button/verb. If you would like to map the LoadCode functionality to a menu button or verb, however, then call `JS.LoadGamePrompt ()` in said button/verb to bring up the "Paste your save code" popup, which will in-turn call the `LoadGameCode` function when the player hits submit on the prompt. See the "SaveCode" and "LoadCode" commands included in the library as an example.

**For more detail on how to add additional "game"/timer attributes to the SaveString and more detail on editing the `LoadGameCode` function for debugging/compatibility, see the Advanced Use section below!**

## Included functions and how they work
There are 3 primary pieces to this functionality: The `SaveGameCode` Quest function, the `LoadGameCode` Quest function, and the _SaveLoadJavaCode.js_ javascript. There are also additional functions `SaveCheckpoint`, `LoadCheckpoint`, `GetSaveGameCodeDelims`, `GetSaveCheckpointDelims`, `first_timeSLC`, and `other_wiseSLC`
### The `SaveGameCode` function
`SaveGameCode(ShowCodePopupFlag)` where `ShowCodePopupFlag` is a boolean input parameter. 

`SaveGameCode(True)` will generate the encoded savecode and present it to the player in a popup window.
`SaveGameCode(False)` will not bring up the popup window.

Additionally, `SaveGameCode` returns the generated SaveString as an output if you set a variable equal to it. (i.e. `X=SaveGameCode(True)` or `X=SaveGameCode(False)` will set `X` equal to the generated savestring.)

I encourage you to look at the source code to learn more, but at a high level the `SaveGameCode` function works by parsing through all objects, exits, and turnscripts in the game to save as many changeable attributes as possible in the form of a long 'SaveString'. There are some limitations to this (see the 'Limitations' section farther down), but for most applications the SaveString that is created is enough to completely recreate the player's game state when fed back in to the `LoadGameCode` function. And all of this happens more or less automatically after installing the library and javascript, so it can potentially be added on to nearly any existing game (barring limitations)!

**New with v3.0**, `SaveGameCode` will now look to see if a `game.SaveAtts` and/or `game.SaveTimers` stringlist attribute(s) exist. It expects the `game.SaveAtts` attribute to contain the string names of additional attributes attached to the `game` object that you would like to save, and it expects the `game.SaveTimers` attribute to contain the string names of timer objects you would like to save. **Without creating these stringlist attributes and adding entries to them, timers and user-created attributes attached to the `game` object will NOT be saved!**

Without editing the function yourself, the `SaveGameCode` function will not save any script attributes, delegate attributes, commands, "look" attributes, "description" attributes, basic dictionaries (it DOES save objectdictionaries and stringdictionaries), nor basic lists (it DOES save stringlists and objectlists). In some cases, (such as excluding scripts, "look", and "description", for example), this is to save on the size of the SaveString and decrease the chances of a banned character showing up in the SaveString, as these attributes typically won't change mid-game due to user action. In other cases, (such as basic lists, basic dictionaries, etc), it is because there is no easy way to identify and/or parse these objects in a modular way.

After creating this SaveString, it is fed into a javascript function, `JS.CreateSaveCode`, contained within the _SaveLoadJavaCode.js_ javascript file. This javascript function converts the SaveString to base64 encoding, then provides the code back to the player in a message box. The message box has a 'Copy to Clipboard' button that will copy the code to the player's local clipboard so they may paste it in a notepad file, or they may highlight and CTRL+C the code themselves. 

Why do we encode the SaveCode to base64 you may ask? This is purely to add a layer of difficulty in parsing the savecode and directly editing their save state to 'cheat'. With v3.0, using the LZ-String library, these savecodes are now compressed to further reduce their size. Admittedly, savvy players may still be able to take the code, decompress it, convert it to a readable string, edit the attribute code, then convert it back to base64 in order to load, but the average player will likely not go to such lengths. Nevertheless, keep in mind that if you use this library, there is always the chance of a player decoding their savecode to view/edit it directly, and **in such cases they will be able to directly see the names and values of all objects and attributes saved**. Keep this in mind and be sure not to name any of your objects or attributes names that you will regret people seeing later :).

### The `LoadGameCode` function
`LoadGameCode(SaveString)`

You probably can guess, but the `LoadGameCode` function is responsible for parsing a given SaveString, converting it back into usable object and attribute data, and updating the corresponding attributes in the game to recreate the player's saved state.

At a high level, the proper way to call the `LoadGameCode` function is actually not to call the function at all. Instead, what ideally would happen is you would call the `JS.LoadGamePrompt()` javascript function (again, a part of the _SaveLoadJavaCode.js_ file) that will bring up a popup prompting the player to paste in one of their base64-encoded save codes (see the included `LoadCode` command pattern for an example of how to do this). After pasting in the code and hitting the submit button, the javascript will decompress and convert the base64 back into a readable SaveString, THEN pipe that readable SaveString back to the `LoadGameCode` quest function to parse through. Theoretically, you could paste a locally-stored SaveString created by `SaveGameCode` directly into `LoadGameCode` and it will load the game just as well.

Again, I highly encourage you to look at the source code directly, as editing the `LoadGameCode` function will be one of the primary ways for you to debug implementation of this library as well as ensure compatibility between save codes from different game versions (again, more on this later), but essentially, the parsing flow works like this: 
1. The `LoadGameCode` function first checks to confirm that the code belongs to the same game by comparing against the `game.gameid` value
2. If the savecode DOES belong to the same game, then it then proceeds to compare the `game.version` of the save with the `game.version` of the base game you're loading to. 
    1. If the versions are the same, then it proceeds as normal and will replace all existing attribute values with those found in the savecode. 
    2. If the saved version is NEWER than the game they're trying to load to, then it will prevent the player from loading the new save into an old game. 
    3. If the saved version is OLDER than the game they're trying to load to, then it prompts the player on whether they want to continue. If so, it sets some flags (the "upgradesave" flag, specifically) to let the rest of the function know that the save being loaded is from an older game version. At the moment, the function will simply replace all existing attribute values with those found in the savecode (like in the versions equal case), but this might require some massaging to work for your particular game. More on tips for maintaining compatibility with old saves later, but this "upgradesaves" flag is how you would set logic for certain behavior only when loading from an old save.
3. The function will then go through and convert the object.attribute pairs in the SaveString to reference the corresponding object.attribute pair in the game being loaded, if such an object/attribute exists. 
    1. If a savecode contains an object or attribute that DOES NOT exist in the game when loading, then it will simply skip trying to update that attribute and move on (UNLESS that object/attribute present in the savecode was created mid-game by player action).
4. It will check if the saved attribute is already equal to the game's current attribute. If so, it will not bother changing it. If they're different, it will update the value to the one found in the SaveString. If the attribute does not exist, but its parent object does, then it will CREATE that attribute.
    1. **KNOWN BUG: It will always think two non-empty lists/dictionaries are not equal and update them on load. I'm not sure why. It shouldn't be an issue when loading a save from the same game version. Might be something to worry about when loading from old saves though...**
5. The function will take note of the `game.pov` and `game.pov.parent` attributes, and not update them until the very end. This will ensure the rooms are all in their proper state before moving the player. This also means that you CAN have the player character (`game.pov`) change mid-game and this function should be able to account for that and load just fine.
6. AFTER updating nearly all object attributes but BEFORE updating `game.pov` and `game.pov.parent`, the `LoadGameCode` function will update the "grid_coordinates" and "saved_map_for_..." attributes, if they exist. The former is a special attribute in Quest 5.8 that stores all of the player's current map data, allowing the function to restore the player's map at time of load. Because the "grid_coordinates" and "saved_map_for..." attributes are dictionaries of dictionaries, they need to be saved and loaded in a special way compared to the rest of the objects.
    1. The "saved_map_for_..." attribute is actually a user-created attribute that won't exist unless YOU (the author/coder) specifically create it. The use of this attribute would be to possibly save map data when teleporting the player in-game, so the map is restored when they teleport to/from different locations. The "saved_map_for_..." naming convention and teleporting utility both come from the [https://docs.textadventures.co.uk/quest/showing_a_map.html](https://docs.textadventures.co.uk/quest/showing_a_map.html) tutorial section on teleporting the player. See that tutorial for more details.
7. After updating the "grid_coordinates" and "saved_map_for_..." attributes, the function finally updates the `game.pov` and `game.pov.parent` (assuming no errors were thrown), and let's the player continue to play where they left off.
### The `SaveCheckpoint` function
`SaveCheckpoint(CheckpointName)` where `CheckpointName` is a string input that you would like to name your checkpoint.

`SaveCheckpoint` works very similarly to `SaveGameCode`, except instead of saving the SaveString to present it to the player, it instead will save a SaveString to a `game.checkpoints` stringdictionary. If `game.checkpoints` does not exist when `SaveCheckpoint` is called, then it will create it.

`SaveCheckpoint` will save everything that `SaveGameCode` does (including the game attributes and timers noted in `game.SaveAtts` and `game.SaveTimers`) EXCEPT it will not save the `game.checkpoints` attribute, so loading one checkpoint will not overwrite others. 

When it saves to `game.checkpoints`, the `CheckpointName` input parameter will be the key with the SaveString as it's value. If a CheckpointName already exists, then the function will simply overwrite it. Re-using checkpoint names is safe and, in-fact, ENCOURAGED, as creating too many checkpoints can drastically increase the size of your game.

This is useful for saving checkpoints internally that can be loaded internally using the `LoadCheckpoint` function.
### The `LoadCheckpoint` function
`LoadCheckpoint(CheckpointName)` where `CheckpointName` is the string name of the checkpoint that you would like to be loaded.

`LoadCheckpoint` works very similarly to `LoadGameCode`, except it will not print any messages and it will not overwrite existing checkpoint data. It will also only load existing checkpoints. If it cannot find a matching checkpoint in `game.checkpoints`, it will throw an error.

Useful for loading internally-created checkpoints (i.e. after a "you have died! Would you like to reload before you died?" type screen, for instance).

### The `GetSaveGameCodeDelims` function
`GetSaveGameCodeDelims()` returns a stringlist of the delimiters used by the `SaveGameCode` function.

Useful for checking whether a user-entered input contains a banned delimiter before letting them change an attribute, (i.e. like in a "enter your name" screen taking user input to change the `player.alias` attribute). As a reminder, if any attributes saved by `SaveGameCode` contain a banned delimiter, the game will not save/load properly.

### The `GetSaveCheckpointDelims` function
`GetSaveCheckpointDelims()` returns a stringlist of the delimiters used by the `SaveCheckpoint` function.

Useful for checking whether a user-entered input contains a banned delimiter before letting them change an attribute, (i.e. like in a "enter your name" screen taking user input to change the `player.alias` attribute). As a reminder, if any attributes saved by `SaveCheckpoint` contain a banned delimiter, the game will not save/load checkpoints properly.

### The `first_timeSLC` and `other_wiseSLC` functions
**New with v5.0!**

`first_timeSLC(idString) {script}` mimics the behavior of the built-in `firsttime` script, running `script` once the first time it is encountered, but does so in a way that is compatible with this library (UNLIKE the built-in `firsttime` script).

`other_wiseSLC(idString) {script}` mimics the behavior of the built-in `otherwise` script, ignoring `script` the first time it is encountered and running it on all subsequent encounters, but does so in a way that is compatible with this library (UNLIKE the built-in `otherwise` script).

They both do this by keeping storing a uniqueid in the `game.SaveLoadCode_firsttimetrigger` stringlist, `first_timeSLC` only running `script` if its uniqueid ISN'T in that list, and `other_wiseSLC` only running `script` if its uniqueid IS in that list. The user can supply their own uniqueid by entering their own `idString`, however if `idString` is left empty ("") then the functions will simply use the `script` itself as the uniqueid. 

The easiest way to use these functions is to leave the `idString` parameter as an empty string ("") and let the `script` itself be used as a uniqueid, but note that `first_timeSLC` and `other_wiseSLC` functions must have **UNIQUE** scripts for this to work properly. **For cases where two or more `first_timeSLC` or `other_wiseSLC` functions share the same script, the user MUST enter in their own `idString` for the function to work properly!**

_**PLEASE NOTE THE FOLLOWING REGARDING `first_timeSLC` AND `other_wiseSLC`:**_
* `idString`'s must be unique across all `first_timeSLC` functions AND `other_wiseSLC` functions. In other words, a `first_timeSLC` function CANNOT share a uniqueid with an `other_wiseSLC` function, nor vice-versa.
* Neither `first_timeSLC` nor `other_wiseSLC` will be able to access local variables (similar to functions like `ShowMenu` or `Ask`). You may need to update your game accordingly to accommodate this!
* Comments in the `script` will be ignored when using the script as the uniqueid! So if two `script`s have identical executable code but different comments within them, the library will still treat the scripts as identical when saving them as uniqueids and thus these functions won't trigger properly.
* If you decide to let the script be the unique id (leave `idString`=`""`), make sure the script does not change between versions of your game that you wish to remain compatible! (If you anticipate this may be a concern for you, then make sure you set `idString` to a custom unique id that WON'T change between versions)
## Limitations and Workarounds
As written, the functionality currently has the following limitations:
* The firsttime {} and otherwise {} scripts are session-based in Quest. This means that scripts of this nature will run once per SESSION. When combined with SaveLoadCode, this could lead to scenarios where firsttime/otherwise scripts run more or less than they should. **New with v5.0: To get around this, all instances of firsttime {} and otherwise {} must be replaced with the libary-safe `first_timeSLC("") {}` and `other_wiseSLC("") {}` functions, respectively!** 
    * Otherwise, if the player encounters a firsttime script, then loads a SaveCode made BEFORE they encountered that firsttime script, the firsttime script will NOT trigger again in the same session, even after loading the SaveCode. Similarly, if the player loads a SaveCode AFTER encountering a firsttime script, restarts their game session, then loads that SaveCode, then that same firsttime script will trigger AGAIN if the player hits the same conditions again.
    * firstenter and beforefirstenter scripts should work properly. Similarly, the built-in `{once}` and `{notfirst}` text processor scripts will also work properly.
* Non Unicode or UTF-16 characters are NOT allowed in any object names, attribute names, nor attribute values, as non-Unicode and non-UTF-16 characters cannot be converted to Base64 properly
    * In most cases, you should be able to account for this limitation fairly easily, as the most word-heavy attributes ("look" and "description") are excluded by default, as are any scripts that might create msgs with special characters. As long as you don't include special characters in the names of objects/attributes and don't have any strings/lists/dictionaries with special characters in them, you should be fine.
    * If you DO have a banned character in your SaveString, then you will get an error instead of a savecode in the "Copy your save code" prompt.
* `SaveGameCode`/`LoadGameCode`/`SaveCheckpoint`/`LoadCheckpoint` does not save/load the following datatypes: scripts, scriptdictionaries, delegates, command patterns, basic dictionaries, nor basic lists.
    * You can still have these datatypes in your game, the functions just won't save/load them. So if you DO have them, make sure they don't change mid-game.
    * One exception to the the dictionary rule is that it DOES save the "grid_coordinates" attribute (and "saved_map_for_..." attributes if they exist) which is a basic dictionary containing more dictionaries. It saves these "grid_coordinates" attributes through special parsing, but it is only able to do so because it knows exactly what to expect. Using the code that exists to parse "grid_coordinates" as a guide, one probably _could_ create a modular solution for dictionaries that at least go only one level deep, but that seems like WAY more effort than I would like to put in for what is generally an edge case. If you would like to try and end up being successful, however, I will happily update my library with your code and credit you.
* `SaveGameCode` will not save the "look" nor "description" attributes on any object.
    * This is partly to save on space, as these attributes are generally very long and typically do not change mid-game, so there would be no need to update them with a save. Additionally, these attributes are where one would most likely put special characters that could not be converted to base64, so yet another reason not to save them. If for whatever reason you NEED to save them, then call them out specifically (**See the section on adding your own attributes to the SaveString farther down**)
* `SaveGameCode` will not _automatically_ save any attributes attached to the "game" object besides `game.version`, `game.gameid`, `game.timeelapsed`, `game.pov`, `game.lastlinkid`, `game.lastoutputsection`, `game.currentturnoutputsection`, `game.lastturnoutputsection`, `game.lastobjects`, `game.menuoptionskeys`, `game.menuoutputsection`, `game.SaveLoadCode_firsttimetrigger`, `game.menuallowcancel`, `game.disambiguating`, and `game.textprocessor_seen`.
    * To save additional attributes attached to the "game" object, the author will need to create a `game.SaveAtts` stringlist attribute and populate it with attribute names attached to the `game` object that you'd like to save. (**See details below on how to do this!**)
* SaveGameCode will not _automatically_ save which timers are enabled/disabled at time of saving. 
    * If there are any timers in your game, be sure to create a `game.SaveTimers` stringlist attribute and populate it with the names of your game's timers that you'd like to save the status of. (**See details below on how to do this!**)
    * In all honesty, I do not use timers very often (I stick to turnscripts for most things), so I did not truly test how well these functions will save the timer states. The SaveGameCode function already saves the game.timeelapsed attribute, and if the timer name is in `game.SaveTimers` it will save all the timer's status attributes at time of save, so it theoretically should properly save timer state. But if not, let me know!
    * Another possible workaround would be to prevent saving in locations where timers are active, though you would need to create your own code to do this.
* **As of v2.0**, the `SaveGameCode`/`LoadGameCode`/`SaveCheckpoint`/`LoadCheckpoint` functions DO support **objects** getting created/destroyed during gameplay and it will support attributes that are **created** during gameplay, but it will NOT capture **attributes** that are _destroyed_ during gameplay. Additionally, you will encounter errors if trying to load a save state after an object has been destroyed if that object still existed in the save state you're trying to load. Furthermore, you may run into issues if the objects that _can_ be created/destroyed by the player change between game versions, as the functions will always create/destroy the objects as defined in the **save**. 
    * As before, an easy way to not have to worry about this is if objects are neither created nor destroyed during gameplay or between versions. Objects _can_ be added/deleted between game versions and old saves will still load, but any objects present at time of save that don't exist at time of load won't be updated or created unless they got created **during** gameplay. One way around destroying/creating objects is to have a separate room, inaccessible by the player, that 'destroyed' or 'created' objects are moved in and out of, rather than actually being destroyed/created mid-game. For instance, when a goblin dies, move them to a hidden room and set a "dead" flag on them to reference with your logic later. This may or may not work for your game, so it may take some experimentation.
* By-default, the `LoadGameCode` function will automatically replace all contents of lists and dictionaries with the contents of the lists and dictionaries at time of save. 
    * While this will typically be fine for saves and loads between identical game versions, when loading from an OLDER game version, this may not be ideal. For instance, if your game is using a pre-set list/dictionary as a reference for NPC conversation topics or a shop inventory and you decide to add or remove items from the list/dictionary between game versions, then replacing the contents of that list/dictionary from an old save may not be desired.
    * One way to account for this is simply to be careful that no pre-filled lists/dictionaries change between game versions.
    * Another way to account for this would be to attach those pre-filled lists/dictionaries to the "game" object so they're automatically skipped. However, if the contents of that list/dictionary can change mid-game, then you will have issues with it not getting updated. 
    * Unfortunately, there is no "one-size-fits-all" approach to this issue of compatibility, so this is one of the areas where special care should be taken to edit the `LoadGameCode` function between game versions to ensure old saves remain compatible (if desired).
* `SaveGameCode` uses 4 delimiters to separate the entries in its SaveString, D1-D4. These delimiters, by default, are `∂` `∏` `;` and `∑`. The D1 delimiter (`∂` by default), D2 delimiter (`∏` by default), and D4 delimiter (`∑` by default) CANNOT be present in any object names, attribute names, or attribute values that you intend to save. The D3 delimiter (`;` by default) CANNOT be present in any object names or attribute names, but CAN be present in an attribute's value. This is because D3 MUST be the delimiter used to separate List entries in order to load lists properly.
    * These delimiter variables are set right at the beginning of the `SaveGameCode` function. If the default delimiters won't work for you, you can edit the function to use your own. The SaveString appends the end of itself with the 4 delimiters you used, so `LoadGameCode` will know how to delimit the SaveString no matter what `SaveGameCode` function created it. **The only restrictions on custom delimiters are that they must be a single character in length and cannot be a special (non-Unicode or non-UTF-16) character that cannot be converted to base64**
* `LoadGameCode` assumes that the `game.version` will be numerical in nature, and while you can have as many decimal digits as you like, `LoadGameCode` will only compare **the first two levels** of the version and ignore everything after the second decimal when determining compatibility! This is consistent with standard "semantic versioning" schemes where the 3rd decimal level and beyond in a version number should denote only minor patches that are compatible with the original baseline.
    * i.e. if a game has v3.02.2.3 and v3.02.5.1, LoadGameCode and LoadCheckpoint will consider both of these versions equal as they will only grab the "3.02" from each and ignore everything after that second decimal
    * A error will likely be thrown if your game.version contains any letters
* Reminder that if an attribute is found in the SaveCode that does not exist in the current game, but the parent object that it's attached to DOES exist, then `LoadGameCode` will CREATE that attribute. Adding more attributes in this way shouldn't cause any issues by itself, but still wanted to call this out in case you run into issues with attributes being created.
    * A new debug message has been added in v2.0 to call out when an attribute is created. See how to turn debug mode on in the 'Advanced Usage' section below.

# Advanced Usage
## How to add additional "game" attributes and/or timer attributes to the `SaveGameCode` function
As noted above, by-default SaveGameCode will not save any attributes attached to the "game" object besides game.version, game.gameid, game.timeelapsed, and game.pov. Additionally, since there is no way to modularly list all timers in the game (like there is for AllObjects(),AllExits(), or AllTurnscripts()), SaveGameCode will not save any attributes attached to timers by-default. There is a way around this though: the `game.SaveAtts` and `game.SaveTimers` stringlist attributes.

To save other `game` attributes, you will need to create a stringlist `SaveAtts` attribute under the `game` object. Fill this list with the names of other game attributes you would like to save. For example, if you created a `game.Time` attribute and would like to make sure this attribute is saved, then you would add "Time" to the `game.SaveAtts` list.

To save timers, you will need to create a stringlist `SaveTimers` attribute under the `game` object. Fill this list with the names of any timers you have created and would like to save. For example, if you created a timer named BeeTimer, then you would add "BeeTimer" to the `game.SaveTimers` list.

If for whatever reason you don't want to create these attributes to save your timer/game attributes, there is another (harder) way...

### **Old way: Editting SaveGameCode directly**
If you downloaded and applied the custom "SaveLoadCodeFunctionsLibrary.aslx" library, then the `SaveGameCode` function will be hidden under the "Show Library Elements" filter on the bottom-left corner of the interface. After removing that filter to reveal the hidden functions, you can then save an edittable copy of `SaveGameCode`.

In your edittable copy, it is easiest if you view the function in code view. Scrolling down, I have noted a section with "***". The comments in this section are fairly self-explanatory, but this is the recommended location that you put your additional attributes. Added attributes should use the template:
`SaveString=SaveString+{string objectname}+D2+{string attributename}+D2+{datatype string}+D2+ToString({attribute value})+D1`

To add the "enabled" attribute for a timer named "BeeTimer", for instance, in this section you would add:
`SaveString=SaveString+"BeeTimer"+D2+"enabled"+D2+"boolean"+D2+ToString(BeeTimer.enabled)+D1`

If you aren't sure of the datatype, then you could also enclose use the TypeOf() function on the attribute value. For example, to add a custom "TimeOfDay" string attribute from the "game" object where you aren't sure what datatype "TimeOfDay" is, you could add:
`SaveString=SaveString+"game"+D2+"TimeOfDay"+D2+TypeOf(TimeOfDay)+D2+ToString(game.TimeOfDay)+D1`

You can add as many custom attributes to this section in this way, with each additional attribute on it's own line. Just be sure to follow the same datatype and special character restrictions listed above, or you will run into issues when loading.

NOTE: If you want to do this, you will also need to edit `SaveCheckpoint` in the same way.

## How to have certain scripts always run after loading with the `game.AfterLoadCodeScript` attribute
**As of v4.0**, you can now add an optional `AfterLoadCodeScript` script attribute to the `game` object which execute run after every successful load with the `LoadGameCode` or `LoadCheckpoint` functions. This `game.AfterLoadCodeScript` script will be the very last thing the loading functions execute on a successful load.

If you plan on making savecodes from older game versions compatible with newer game versions, this `game.AfterLoadCodeScript` would be a great place to put the calls for your "upgrade" scripts to ensure the older save loads properly.

## How to exclude certain attributes from being saved using the `ExcludeSaveAtts` attribute
**As of v4.0**, you can now add an optional `ExcludeSaveAtts` stringlist attribute to any object to denote whether there are any attributes on **that** object that you don't want saved by `SaveGameCode` or `SaveCheckpoint`. When saving, the `SaveGameCode` and `SaveCheckpoint` functions will look to see if an object has an `ExcludeSaveAtts` attribute, and if so then they will NOT save any attributes on that object with a matching string attribute name in that `ExcludeSaveAtts` stringlist.

This attribute can be added to any object OR exit.

*As a reminder, this `ExcludeSaveAtts` attribute is not necessary for the `game` object as saving `game` attributes require inclusive callouts, rather than exclusive exclusions.*

## How to edit the `LoadGameCode` function to account for compatibility
Unfortunately, there is no "one-size-fits-all" approach to this issue of compatibility, so it will come down to you as the author to make sure you edit the `LoadGameCode` function on new game versions to properly account for compatibility for YOUR game. There are some general tips:
* Non-list and non-dictionary attributes should be generally easy to deal with, as you can pretty much guarantee that as long as the attribute exists in both versions that you will probably want to update it on load. BUT this may not always be the case. For instance, if you had a flag that was set to True in one version of the game that should now be False due to the underlying logic changing. Keep cases like these in mind when editing for compatibility!
* Think hard about whether the contents of a list/dictionary from a previous save should completely overwrite the contents of the same list/dictionary in the newer game version. If so, then great! You can just let the `LoadGameCode` function overwrite the list/dictionary on load by-default. If not (i.e. you added something new to the list between versions that you want to show up), then you may need to introduce special logic for that list/dictionary (**See the "ReplaceContents" variable below as well.**)
* You could consider adding a check to the `LoadGameCode` function that will only allow it to load older save versions from a titlescreen/starting screen. Why? This way you ensure that you always have a set of 'default' attributes to build on top of. This way you can ensure that if you want to "add" to an existing list/dictionary (See `ReplaceContents` variable below), you are adding on top of the default value. Though be sure to also consider the next bullet...
* Make note when updating areas of your game that the player could already access in a previous version! Take the following example: In v1.0 of your game, the player enters a forest and gets their money stolen, but in v2.0 you decide it would be better for the player to instead receive a sword when entering the forest. If the player makes a save AFTER entering the forest in v1.0, then tries to load that save in v2.0, then they will, by-default, load in with no money and no sword.
    * In this example, you would need to either put in some kind of check in `LoadGameCode` to update the player's money value and add a sword to their inventory based on some flag (i.e. `If (Forest.visited=True)`), OR simply prevent the player from loading v1.0 saves on the v2.0 game. In the latter case, there is a special variable, `OldestAllowedVersion`, built in to `LoadGameCode` to help you (more on this below). 

There are several built-in variables in the `LoadGameCode` function to help you with altering the code to your game's needs: `OldestAllowedVersion`, `DebugMode`, `ReplaceContents`, and `upgradesave`
### `OldestAllowedVersion` Variable and `game.LoadGameCode_OldestVersion`
The `OldestAllowedVersion` variable is something that you should set for YOUR game with each new version. As the name implies, this is the oldest game version that you will allow players to load saves from.

**As of v4.0**, you can now create a `LoadGameCode_OldestVersion` attribute on the `game` object of datatype "double". 
* The `OldestAllowedVersion` variable will look for and read off of this `game.LoadGameCode_OldestVersion` attribute to determine what the oldest allowed game version should be. 
* If this `game.LoadGameCode_OldestVersion` attribute does not exist, or you do not wish to create it, then `OldestAllowedVersion` will default to the hard-coded value in the `LoadGameCode` and `LoadCheckpoint` functions (=0.0 by default).

If `OldestAllowedVersion=0.0`, as it is by default, then the player will be able to load saves from ANY game version. 

If `OldestAllowedVersion=game.version`, then the player will not be able to load saves from previous game versions AT ALL (as the oldest allowed save version is the current game's version)

If, for instance, `OldestAllowedVersion=2.1', then the player will only be able to load saves from game version 2.1 or newer (won't be able to load saves from v2.0, for instance).

**Limitations for this variable:** Like the restriction on the game.version attribute, this variable assumes that its value will be either a single digit or single-decimal double (i.e. 1.2). It could probably handle negative values, but that would effectively have the same effect as setting it =0 as far as logic goes.

### `DebugMode` Variable
Set to `False` by-default, editing the function to set this variable to `True` early in the function will enable a number of helpful messages during the load process. For instance, it will list out each detected object, attribute, datatype, and value in the SaveString, and whether or not the function is updating it during load.

Very useful for checking that the function is updating the attribute you think it is, when you think it should!

### `ReplaceContents` Variable
This variable determines whether lists/dictionaries have their contents completely replaced on load (if ReplaceContents=True), or if the contents of the SaveString list/dictionary are ADDED to the contents in the current game (if ReplaceContents=False).

In the section of `LoadGameCode` that parses lists/dictionaries, there is a check to see if `upgradesave=True` or if `upgradesave=False` (more on that variable below). Right now, by-default, `LoadGameCode` will behave the same either way and set `ReplaceContents=True` for both cases. BUT if you want special logic for when loading from an older save, then under the `if (upgradesave=True) {` section you should add logic for when you might want `ReplaceContents=False`.

**Limitations for this variable:** As it is currently coded, when `ReplaceContents=False` any duplicates in the effected lists/dictionaries will be removed! If your lists/dictionaries are supposed to have/allow duplicates, this may be an issue.

**ALSO! If you want to set `ReplaceContents=False` at any point, then it is HIGHLY recommended that you limit loading to a start/title screen!**

### `upgradesave` Variable
Unlike the other three, you should **NOT** change the value of this variable in the function.

Instead, the utility of this variable is that this variable is only set to `True` when the function is trying to load a save from an older game version. In addition to the already-existing logic, if you wish to add your own to your edited version of `LoadGameCode`, you may find it very helpful to key off of this boolean to allow for special logic that only triggers when trying to upgrade from an older save!