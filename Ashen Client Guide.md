# ASHEN WOW GIGACHAD CLIENT SETUP GUIDE ™ 
Hey hey people, I've been putting off making a video so I've decided to make a text guide for the time being
This client setup guide goes through *ALL* the bells and whistles for the standard vanilla 1.12.1 client. I will not be covering ANYTHING for the 1.14 clients, proxies, or their addons.
This guide is for Windows (or doesn't cover much about linux). Check out the [pinned post](https://discord.com/channels/1412156063788040214/1436766972896477204/1436767564800725002) in #🐧-wow-on-linux if you need assistance with linux
With that in mind, if you think I've missed something cool, please share.
If you have any questions, concerns, or other feedback please let me know.

## SECTIONS/CHECKLIST:
### 1. [Initial Setup](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#1-initial-setup-1)
* Downloading, extracting the game
* Changing realmlist
* Deleting/Disabling WDB/cache
### 2. [First Wave Troubleshooting](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#2-first-wave-troubleshooting-1)
* Known issues
* Data Execution Prevention exception for client mods
### 3. [ClientMods](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#3-client-mods)
* Nampower
* SuperWoW
* VanillaTweaks
* UnitXP_SP3
* VanillaHelpers
* PerfBoost
* ~~Interact~~
* WeirdUtils
* ClassicAPI
* GudaIO
* Reliquary
* HearthDB
* VanillaFixes
* DVXK
* Vanilla MultiMonitor Fix
### 4. [Addons](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#4-addons-1)
* Manual/Auto Installation
* Recommended Addons, and Lists
### 5. [Bonus Patches](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#5-bonus-patches-1)
* TBC Retexture
* Music Patch
* Blood Patch
* Water Patch
* Darker Nights
* Sound Patches
### 6. [FAQ](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#6-faq-1)

## 1. INITIAL SETUP

### 1-A. DOWNLOAD/EXTRACT CLIENT
Any clean vanilla (1.12.1) client will do. We're going to be customizing it, so find a clean copy. You can download the [TinyWallClient](https://shorturl.at/oQmjW), a 1.12.1 client from Archive.org or from a *standard* vanilla server.
Extract this to a folder you have rights to, such as a your desktop. Program files is *NOT* recommended as users don't have rights there.
I recommend renaming the folder to keep things tidy. Something like `WoW`, I will be calling this `the WoW folder` going forward. I may accidentally call it `the Wallcraft folder`, as this guide was originally written for Wallcraft.

### 1-B. CHANGE REALMLIST
In the root of the WoW folder, there's a file `realmlist.wtf`. Changes the contents of this file to the code block below. Don't add any new lines, or any other information. 
```set realmlist ashen-wow.space```

### 1-C. DELETE/DISABLE WDB FOLDER
Before playing on Ashen WoW the `WDB` folder found in the WoW folder should be deleted. Be sure to do this while there are no wow windows open, as the `WDB` folder is overwritten every time the game closes. The WDB folder contains cached information, and should be deleted regularly to allow updates to take full effect.
To disable the cache, create a file called `wdb.txt`, then rename it to `wdb` removing the `.txt`. The downside is more downloading, and possibly longer loading times but on the other hand you'd never have to clear your cache.

## 2. FIRST WAVE TROUBLESHOOTING
Perform a first run of wow.exe, login, check your settings and see if you're running into any issues. Even if you're not running into any issues, you will need to do the steps in  [2-E. Data Execution Prevention](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Ashen%20Client%20Guide.md#2-e-doesnt-launchquickly-flashes-on-screen----data-execution-prevention) for client mods to work properly. Poor performance (lag, stuttering) maybe addressed by the client mods up next.
If your issue isn't covered here, be sure to bring it up in #🤝-help-general. Someone else might have a solution.

### 2-A. BLACK SCREEN BUG
> It launchs into a black screen, or the game's screen goes black when changing the video settings to Windowed/Fullscreen.

To fix this, you can change your settings file manually. Navigating from the WoW folder its at `WTF/Config.wtf`
Change the relevant settings in the `Config.wtf` file to:
```
SET gxMaximize "1"
SET gxWindow "1"
```
Or simply download and extract this [zip](https://www.mediafire.com/file/ai0x81igceo06co/Blackscreen_Fix.zip/file) to your wow directory, overwriting.

### 2-B. Settings not saving
> Settings for things like video, interface, or addons don't persist between relaunches/game sessions. 

Torrent clients tend to make folders read-only when seeding, so you may need to stop your torrent client or remove the torrent. Afterwards, right click on the WoW folder click on Properties and un-check the read only flag. Click Apply, and Okay.
When changing settings in game, be sure to log out or properly `/exit` to make sure your settings are saved. If you alt-f4, disconnect, or crash your settings may not be saved.

### 2-C. Standard Vanilla Spells/Items Cached
> You start up the game and see stats on items for a different patch 

If this happens the `WDB` folder, in the WoW folder needs to be deleted.
Be sure to do this while there are no wow windows open, as it is overwritten every time the client closes. This should be done again if you're running into any issues in the future. The WDB folder contains cached information, and should be deleted regularly or disabled to allow updates to take full effect.
To disable the cache, create a file called `wdb.txt`, then rename it to `wdb` removing the `.txt`. The downside is more downloading, and possibly longer loading times but on the other hand you'd never have to clear your cache.

### 2-D. Reset Settings Popup/Doesn't Launch
> Hardware changed. Reload default settings? Popup

> Doesn't launch

You can always click no to this popup, but sometimes it draws in the background and it may just appear that wow isnt launching at all. You can see the popup in task manager (wow.exe, but very low memory usage less than 30mb) to confirm this is happening.
This popup is caused by launching a different expansion of wow (Wrath, cataclysm, whatever).
Sometimes you can get the popup to draw properly if you launch the game from the game folder (rather than a shortcut on desktop, or taskbar).
If this doesn't work, you can safely [delete the registry keys](https://www.revouninstaller.com/blog/how-to-edit-delete-and-create-registry-keys/) stored at `HKCU\Software\Blizzard Entertainment\World of Warcraft\Client` and then launch without issue.

### 2-E. Doesn't Launch/Quickly Flashes on Screen  - [Data Execution Prevention](https://github.com/balakethelock/SuperWoW?tab=readme-ov-file#troubleshooting)
> quickly flashes on screen

> doesn't launch at all

This relates more to client mods, which will be covered in the next section. Client mods often inject code, which can be flagged by windows services as malicious, so Windows likes to stop them from running. This Data Execution Prevention setting needs to be disabled for your wow, but should still be enabled globally for security.
The easiest way to access this setting is to search `Advanced System Settings` in the search bar, click on `Settings` in the `performance` section, and then navigate to the `Data Execution Tab` at the top. The most secure setting would be to turn on for all programs, and make an exception for your `wow-tweaked.exe`.
[Screenshots](https://imgur.com/a/dep-data-execution-prevention-exception-L70Xeom)
NOTE: The exception setting needs to be re-applied if you ever move your wow install to another directory.

### 2-F. Popup on Launch from VanillaFixes
> DLL entry point returned an error (259) 

> Make sure you have a compatible game client 1.6-1.12.1

If it was working properly before it'll often work properly on 2nd try, or after a reboot. If the issue persists, check the antivirus to see if any of the client mod DLLs (nampower, vfpatcher, superwow, UnitXP_SP3) got flagged as malicious or quarantined.

### 2-G. Artifacts/Render Issues on custom races or back ported models
> Often impacts Custom Models, and HD patches

You need to enable the Vertex Animation Shaders option in video options, the client must be restarted afterward to take effect. [Video](https://youtu.be/7_3kaPjQn-Y) [Screenshots](https://imgur.com/a/7zQRxNW)

### 2-H. Interface never reloads
> /script ReloadUI() or /reload takes forever, or never completes
Most often I found this issue is caused by taking up too much of the addon space's memory. Only known solution is to reduce how much memory addons are using, disabling addons or replacing addons with leaner alteratives. This issue comes up most often with pfQuest, as it *may* ship with full local support - which loads all locals in memory. Be sure to download pfQuest from a releases tab instead.

## 4. ADDONS
### 4-A. Manual Installation
Addons should be extracted to the `Interface/Addons` folder in the WoW folder. If these folders don't exist, create them. If your addon isn't working, check that following is in place:
* The folder for the addon is named the same as the .toc file inside. (EG: `Interface\Addons\EmoteButtons` with `EmoteButtons.toc` inside)
* If there is no .toc file inside the addon folder, your addon may be in a deeper folder.
* If you're downloading from github, you'll likely need to remove the `-master` from the folder name, or just use the automated steps below.
### 4-B. Automated Installation - [GitAddonsManager](https://gitlab.com/woblight/GitAddonsManager/-/releases)
Simply download it and extract it to it's own folder. EG: `WoW/GitAddonsManager`
Run `GitAddonsManager.exe` and point it to your addons directory (`WoW/Interface/Addons` in the WoW folder). If the `Interface/Addons` folders don't exist, create them. 
Click the + button near the top left and paste in a github/gitlab link and it will install automatically, renaming or moving folders as needed.
This manager can also update addons.
### 4-C. Setting up Addons in game
After logging in to your account, click the `Addons` button in the bottom left of the character selection screen.
Check off the boxes for the addons you'd like to enable/disable. In the upper right hand of the window set your addon memory to 0 (for no limit) or some high value like 256.
When configuring addons in game be sure to logout once you've made changes to ensure they save. If your client crashes, or your disconnect your settings will be lost.

If you're running into issues with addons, feel free to reach out in the #💾-addons-help channel. Someone may be able to help you out

### 4-D. Recommended Addons
Moved big addon list [here](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Addons.md)
* [PerfBoostSettings](https://github.com/tubtubs/VanillaWoWClientModBackup/raw/refs/heads/main/ClientMods/perf_boost/perf_boost%20addon.zip) - Accompanying addon for PerfBoost, has many options for when and what to hide/cull from rendering (players, units, corpses, spell effects).
* [SuperAPI](https://github.com/balakethelock/SuperAPI) Mentioned above, it's the accompanying addon for SuperWoW that addons a mini map button to configure it's features.
* [NampowerSettings](https://github.com/brues-code/NampowerSettings) Mentioned above, configures the Nampower mod in game with a menu opened from the minimap button.

*UI OVERHAULS*
* [WC3 UI](https://github.com/Fiurs-Hearth/WIIIUI)
* [PFui](https://github.com/shagu/pfUI)
* [zUI](https://github.com/Ko0z/zUI) - PFui fork, complete UI replacement
* [ShaguTweaks](https://github.com/shagu/ShaguTweaks)
* [ShaguTweaks-extras](https://github.com/shagu/ShaguTweaks-extras)
* [ShaguTweaks-Mods](https://github.com/TokensWorth/ShaguTweaks-mods)
* [ShaguTweaks-More-Mods](https://github.com/CrimsonHollow/ShaguTweaks-more-mods)

Big addon lists:
* [TubsAddonList](https://github.com/tubtubs/WoWClientSetupGuides/blob/main/Addons.md)
* [Everlook](https://forum.everlook.org/t/list-of-github-addons/18)
* [Github Big Repo of Addons](https://github.com/ericraio/vanilla-wow-addons/)
* [TurtleWoW](https://turtle-wow.fandom.com/wiki/Addons#Full_Addons_List)
* [TurtleWoW - SuperWoW Compatible Addons](https://turtle-wow.fandom.com/wiki/Addons#SuperWoW_Addons)

## 5. BONUS PATCHES
Patches are installed in the data folder, and must be named properly so as to avoid overwriting default patches. Anything Patch-A.mpq to Patch-Z.mpq will generally be safe. Be sure to delete or disable WDB when attempting these patches.
I will suggest a load order, but keep this warning in mind.
```
Patch-A.mpq - TBC Texture Pack
patch-B.mpq - Blood Mod
Patch-C.mpq - Paladin Mount Reskin
Patch-F.mpq - Fog Pushback
Patch-M.mpq - Old World Music Rescore
Patch-S.mpq - Super WoW Selection Circle
Patch-W.mpq - Intra's Water Patch
Patch-Y.mpq - Pretty Night Sky
Patch-Z.mpq - Dark Nights
```

### [Project Reforged (HD Patch)](https://projectreforged.github.io/)
I haven't tested this much personally. Check compatability before using any other patches with this one, it bundles many other patches. *Must* install VanillaHelpers for this patch to work properly.

### [Paladin Mount Reskin](https://www.mediafire.com/file/7r6fy8bncmvv7e4/Red_and_White_Paladin_Mount_Barding.zip/file)
* By Kazgrim
Adds Red or White barding to the paladin mounts. [Screenshots](https://imgur.com/a/S4CeHn1)

###  [TBC Texture Pack](https://mega.nz/file/4YtVlBZL#lwFFaaDEauWIZd0sW53gz8J0dyo_EhmnSsRvaclRwpA)
* Credit: [Finsternis](https://web.archive.org/web/20210925024810/https://model-changing.net/forums/topic/1744-environment-and-city-textures-author-finsternis/?tab=comments#comment-8540)
It replaces some vanilla textures mostly for buildings and ground with TBC textures.

### [Old World Music Rescore](https://www.mediafire.com/file/m0m5xrg9qsqu4pp/Vanilla_OldWorld_Rescore.zip/file)
* Credit: Ported by Tubs, originally for WOTLK by Leeviathan 
This is a custom ported music pack from future expansions. Tuned for Vanilla.

### [Nercomancer Mod](https://github.com/IgnatiousTX/NecroModTurtleWoW/releases/tag/tag1)
* Credit: Ignatious
Replaces Imp, Voidwalker, Succubus and Felhunter models with Floating Skull, Skeletal Warrior, ghost, and Skeletam Mage including some voicelines.

### [Blood Mod](https://drive.google.com/file/d/1dtNAsN4DbB05ZRO7jVWt6gfDe79pxeDW/view)
* Credit: [Ported by Vidooo @ TurtleWoW](https://forum.turtlecraft.gg/viewtopic.php?t=10934), originally for [WOTLK](https://www.youtube.com/watch?v=RFXzQbEK2vc)
Just download and extract to the `Data` folder in your Wallcraft folder. This is called `Patch-Y.mpq` which shouldn't conflict with any other patches. Note, it might cause poor performance during raids.

### [Fog Pushback Patch](https://drive.google.com/file/d/14aHvyfr_ACL-UURbNa_fXRPcfQZoIw8n/)
* Credit: [Vidooo @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?t=10982)
Pushes back Vanilla's view distance fog, drastically increasing view distance. Use /console farclip at your own risk, vanilla does not render extremely high farclip distances with this mod too well. 
eg: `/console farclip 1000`

### [Pretty Night Sky](https://drive.google.com/file/d/1qu99ZS-SQFfTtYodBmZWYiHmxL8QtUY4/)
* Credit: [Vidooo @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?p=70273)
> The modded sky is only visible after 11:00pm server time when the unmodded stars regularly become available to see.

### [Darker Nights](https://www.ownedcore.com/forums/world-of-warcraft/world-of-warcraft-model-editing/599581-dark-nights-mod-vanilla-1-12-1-a.html)
* Credit: Brotalnia
You just need to move this .mpq file to the `Data` folder.

### [Intra's Water Patch](https://discord.com/channels/407664041016688662/1264693803395059742)
Imo the lighting isnt as good and its very transparent, but the animation looks very pretty.
Could look into modding lightingparams.dbc to make it less transparent.
[Mirror Link](https://www.mediafire.com/file/nlq456dkmmmkcym/patch-W.mpq/file)

### [WarlockMutedDemons](https://github.com/spzilyk/Warlock-Muted-Demons)
Replaces warlock minions voice lines with blank files. Just download and extract

### [NoErrorSounds](https://github.com/Macumbafeh/NoErrorSounds/)
Disables error sounds, in particular the spell fizzles when spamming.
Download and extract to the `Sound` folder to the same folder as your wow.exe

### [FishPing](https://github.com/notsureawake/FishPing)
Makes the sound when a fish is on the line a lot more noticable. Adapted from another expansion, using new path but same sound.
Download and extract to the `Sound` folder to the same folder as your wow.exe

### [WC3 Cursors](https://www.mediafire.com/file/wb1l7gg0hpp0vz5/Cursor-Mod.rar/file)
* Credit: [Shlendrian @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?p=66202)
> Copied from Forum Post:
> Made a little Warcraft 3 Cursor Interface Addon, should go well with Fiur's Warcraft 3 UI.
> Please follow Readme.txt Instructions for proper Installation.

### [Classic-Snowfall](https://github.com/Linae-Kronos/Classic-Snowfall)
Something about keybinds firing on "Key up" instead of "Key down", its an improvement I suppose.
If you use pfUI's actionbars, simply enable the option "Actionbar -> General -> Trigger Actions On Key Down". 
If you're not using pfUI's actionbars, then install the [Classic-Snowfall](https://github.com/Linae-Kronos/Classic-Snowfall) addon.

### [Turtle-AutoLogin](https://github.com/MarcelineVQ/turtle-autologin)
This patch adds a login manager to the login screen, saving credentials. Requires SuperWoW and Nampower.
⚠️*WARNING:*⚠️ By default this mod stores locally, and doesn't encrypt credentials! Be sure to follow [these steps](https://github.com/MarcelineVQ/turtle-autologin) to create an environment variable, and enable encryption on the login screen. Logins are saved to `Imports/logins.txt` where you can check that they're being encrypted. Be wary if sharing your wow folder.
To install just extract to the main folder, will place the files needed in `Data/Interface/GlueXML`.

### Other Patches
* [More Sound Mods](https://turtle-wow.fandom.com/wiki/Sound_Mods)
* [Turtle WoW Client Mods](https://turtle-wow.fandom.com/wiki/Client_Mods) - Many of these are designed for turtle wow, but you might have success using some here.

[ImpulseBooster](https://github.com/Warlockbugs/impulse-booster) - I personally don't recommend it, it caused issues for me without any performance gain. Apparently it works better for TBC or WOTLK.

## 6. FAQ
* I don't have a threat meter to recommend. Consult your raid leader, or fellow raiders for a tested, trusted meter.
* [VanillaHelpers64](https://github.com/paokkerkir/VanillaHelpers64/releases) - Probably unstable, haven't tried it. Could hep reduce memory pressure with HD patches though.
* [GudaIO](https://github.com/vatichild/GudaIO) Still looking into it. Limited used for it's own addons?
TODO:
