Welcome to the ModUpdater wiki!

**HOW IT WORKS:**

You can Update any mod that is on raftmodding and even get the unofficial fixes using the new download button that will appear as an arrow next to your mods in the list.

![](https://raw.githubusercontent.com/FranzFischer78/ModUpdater/master/Docs/Images/updatemod%20in%20ui%20helper.jpg)

You can also use the following command:

`UpdateMod NameOfTheModToUpdate`

*The NameOfTheModToUpdate is the name of the mod you see in your modlist in the mods tab. The name can contain spaces...*

![](https://raw.githubusercontent.com/FranzFischer78/ModUpdater/master/Docs/Images/Update%20Mod%20Command.JPG)

Update all of your mods using one simple command:

`UpdateAllMods`

**DON'T FORGET TO RESTART THE GAME AFTER DOING ANY UPDATES**

Also the mod will do a version check on game launch and will change the color of the version in the mod manager according to the status:

* Green for up to date
* Red for update available
* Blue for unofficial fix available
* Orange/Yellow for unknown/misconfigured/outdated mods

The Updater checks for outdated mods and may download alternatives if they exist. For example: *more trash* -> *more trash redux*

The mod gets all the dependencies for you. It will install ModUtils and Extra Settings API by default. *Additionally if any mods have dependencies they will get downloaded automatically too. (WORK IN PROGRESS)*

The mod uses [Extra Settings API](https://www.raftmodding.com/mods/extra-settings-api). It will be downloaded and will run automatically if you don't have it already as it is a dependency for a lot of mods. 

The mod adds different settings in the mods tab extra settings provides:

![](https://raw.githubusercontent.com/FranzFischer78/ModUpdater/master/Docs/Images/settings.JPG)

* Automatically update all mods: Will auto update mods on startup
* Update all mods button: Does what it says
* Enable logging in the console: This may be required if you need support and encounter issue. This might also be useful for developers 


**For Developers:** Please check that article on [my Github Wiki](https://github.com/FranzFischer78/ModUpdater/wiki/For-Developers)

**Contact:**
Discord: FranzFischer#6710

Pls DM me or ping me in the support channels if you encounter any bugs or issues!

**If any of the unofficial mods gets officially released or theres a new unofficial fix ping me in any of the channels so I can update the file containing the unofficial fixes as quickly as possible. I won't be online 24/7 so please be patient if this takes several hours…**

**To-do:**
* Button to delete mods in-game
* Checking for required and optional dependencies