# ASHEN WOW GIGACHAD CLIENT SETUP GUIDE ™ 
Hey hey people, I've been putting off making a video so I've decided to make a text guide for the time being
This client setup guide goes through *ALL* the bells and whistles for the standard vanilla 1.12.1 client. I will not be covering ANYTHING for the 1.14 clients, proxies, or their addons.

This guide is for Windows (or doesn't cover much about linux). I also attempt to cover details about custom servers, though there may be some incompatabilities.

<details>
<summary> SECTIONS/CHECKLIST </summary>

## SECTIONS/CHECKLIST:
### 1. [Initial Setup](#1-initial-setup-1)
* Downloading, extracting the game
* Changing realmlist
* Deleting/Disabling WDB/cache
### 2. [First Wave Troubleshooting](#2-first-wave-troubleshooting-1)
* Known issues
* Data Execution Prevention exception for client mods
### 3. [ClientMods](#3-client-mods)
* [Client Mod Installation Overview](#31-client-mod-installation-overview)
* [Basic Client Mods](#32-basic-client-mods)
  * [VanillaTweaks](#32a-vanillatweaks)
  * [VanillaFixes](#32b-vanillafixes)
* [Essential Client Mods](#33-essential-client-mods)
  * [NamPower](#33a-nampower)
  * [SuperWoW](#33b-superwow)
  * [ClassicAPI](#33c-classicapi)
  * [UnitXP_SP3](#33d-unitxp_sp3)
* [Niche Fixes](#34-niche-fixes)
  * [DXVK](#34a-dxvk)
  * [Vanilla MultiMonitor Fix](#34b-vanilla-multimonitor-fix)
  * [WoWSilicon](#34c-wowsilicon)
* [Graphical Client Mods](#35-graphical-client-mods)
  * [VanillaHelpers](#35a-vanillahelpers)
  * [SaureksCloset](#35b-saurekscloset)
  * [ComfyAtmoshere](#35c-comfyatmoshere)
  * [Lexara](#35d-lexara)
* [Misc Features Client Mods](#36-misc-features-client-mods)
  * [Weapon Draw Mod](#36a-weapon-draw-mod)
  * [WeirdUtils](#36b-weirdutils)
  * [GudaIO](#36c-gudaio)
  * [VanillaMinimapTracking](#36d-vanillaminimaptracking)
  * [Reliquary](#36e-reliquary)
  * [HearthDB](#36f-hearthdb)
* [Optimization Client Mods](#37-optimization-client-mods)
  * [PerfBoost](#37a-perfboost-mirror-original-repo-dead)
* [Honorable Mention (Deprecated, or have Issues)](#38-honorable-mention-deprecated-or-have-issues)
  * [Interact](#38a-interact)
  * [WoWTurbo](#38b-wowturbo)
  * [Turtle ENB](#38c-turtle-enb)
### 4. [Addons](#4-addons-1)
* [Manual Installation](#4-a-manual-installation)
* [Auto Installation](#4-b-automated-installation---gitaddonsmanager)
* [Setting up Addons in game](#4-b-automated-installation---gitaddonsmanager)
* [Recommended Addons, and Lists](#4-d-recommended-addons)
### 5. [Bonus Patches](#5-bonus-patches-1)
* [Graphics](#51-graphic-patches)
  * [TBC Texture Pack](#tbc-texture-pack)
  * [Project Reforged (HD Patch)](#project-reforged-hd-patch)
  * [Blood Mod](#blood-mod)
  * [Fog Pushback Patch](#fog-pushback-patch)
  * [Pretty Night Sky](#pretty-night-sky)
  * [Darker Nights](#darker-nights)
  * [Intra's Water Patch](#intras-water-patch)
  * [Paladin Mount Reskin](#paladin-mount-reskin)
  * [Necromancer Mod](#nercomancer-mod)
* [Sound/Music](#52-soundmusic-patches)
  * [Old World Music Rescore](#old-world-music-rescore)
  * [WarlockMutedDemons](#warlockmuteddemons)
  * [NoErrorSounds](#noerrorsounds)
  * [FishPing](#fishping)
* [Glues/Custom UI Patches](#53-gluescustom-ui-patches)
  * [ComfyLogin](#ComfyLogin)
  * [WC3 Cursors](#wc3-cursors)
### 6. [FAQ](#6-faq-1)

</details>

## 1. INITIAL SETUP

### 1-A. DOWNLOAD/EXTRACT CLIENT
Any clean vanilla (1.12.1) client will do. We're going to be customizing it, so find a clean copy. You can download the [TinyWallClient](https://shorturl.at/oQmjW), a 1.12.1 client from Archive.org or from a *standard* vanilla server.
Extract this to a folder you have rights to, such as a your desktop. Program files is *NOT* recommended as users don't have rights there.
I recommend renaming the folder to keep things tidy. Something like `WoW`, I will be calling this `the WoW folder` going forward. I may accidentally call it `the Wallcraft folder`, as this guide was originally written for Wallcraft.

If you're running on a custom private server (Such as Wallcraft), now would be the time to download and copy any custom patches to the `Data` folder. Other private servers such as Turtle WoW clones provide their own already modified exe which you may have to use.

---

### 1-B. CHANGE REALMLIST
In the root of the WoW folder, there's a file `realmlist.wtf`. Changes the contents of this file to the code block below. Don't add any new lines, or any other information. 

```set realmlist ashen-wow.space```
or the relevant realmlist for your server.

<details>
    <summary> ℹ️ Saving multiple realms </summary>
    Normally you'd overwrite this file entrirely. However, if you add a `#` before any of the lines you can comment them out, leaving your old realms info available for later.
</details>

---

### 1-C. DELETE/DISABLE WDB FOLDER
Before playing on Ashen WoW the `WDB` folder found in the WoW folder should be deleted. Be sure to do this while there are no wow windows open, as the `WDB` folder is overwritten every time the game closes. The WDB folder contains cached information, and should be deleted regularly to allow updates to take full effect.

To disable the cache, delete the `wdb` folder then create a file called `wdb.txt`, then rename it to `wdb` removing the `.txt`. The downside is more downloading, and possibly longer loading times but on the other hand you'd never have to clear your cache.

---

## 2. FIRST WAVE TROUBLESHOOTING
Perform a first run of wow.exe, login, check your settings and see if you're running into any issues. Even if you're not running into any issues, you will need to do the steps in  [2-E. Data Execution Prevention](#2-e-doesnt-launchquickly-flashes-on-screen----data-execution-prevention) for client mods to work properly. Poor performance (lag, stuttering) maybe addressed by the client mods up next.

If your issue isn't covered here, be sure to bring it up on discord. Someone else might have a solution.

Or, if everything is working fine proceed to [client mods](#3-client-mods)

### 2-A. BLACK SCREEN BUG
> It launchs into a black screen, or the game's screen goes black when changing the video settings to Windowed/Fullscreen.

To fix this, you can change your settings file manually. Navigating from the WoW folder its at `WTF/Config.wtf`
Change the relevant settings in the `Config.wtf` file to:
```
SET gxMaximize "1"
SET gxWindow "1"
```
Or simply download and extract this [zip](https://www.mediafire.com/file/ai0x81igceo06co/Blackscreen_Fix.zip/file) to your wow directory, overwriting.

---

### 2-B. Settings not saving
> Settings for things like video, interface, or addons don't persist between relaunches/game sessions. 

Torrent clients tend to make folders read-only when seeding, so you may need to stop your torrent client or remove the torrent. Afterwards, right click on the WoW folder click on Properties and un-check the read only flag. Click Apply, and Okay.
When changing settings in game, be sure to log out or properly `/exit` to make sure your settings are saved. If you alt-f4, disconnect, or crash your settings may not be saved.

---

### 2-C. Standard Vanilla Spells/Items Cached
> You start up the game and see stats on items for a different patch 
> On Wallcraft most gear doesn't bind, but the popup still comes up when equipping

If this happens the `WDB` folder, in the WoW folder needs to be deleted.
Be sure to do this while there are no wow windows open, as it is overwritten every time the client closes. This should be done again if you're running into any issues in the future. The WDB folder contains cached information, and should be deleted regularly or disabled to allow updates to take full effect.
To disable the cache, create a file called `wdb.txt`, then rename it to `wdb` removing the `.txt`. The downside is more downloading, and possibly longer loading times but on the other hand you'd never have to clear your cache.

---

### 2-D. Reset Settings Popup/Doesn't Launch
> Hardware changed. Reload default settings? Popup

> Doesn't launch

You can always click no to this popup, but sometimes it draws in the background and it may just appear that wow isnt launching at all. You can see the popup in task manager (wow.exe, but very low memory usage less than 30mb) to confirm this is happening.
This popup is caused by launching a different expansion of wow (Wrath, cataclysm, whatever).
Sometimes you can get the popup to draw properly if you launch the game from the game folder (rather than a shortcut on desktop, or taskbar).
If this doesn't work, you can safely [delete the registry keys](https://www.revouninstaller.com/blog/how-to-edit-delete-and-create-registry-keys/) stored at `HKCU\Software\Blizzard Entertainment\World of Warcraft\Client` and then launch without issue.

---

### 2-E. Doesn't Launch/Quickly Flashes on Screen  - [Data Execution Prevention](https://github.com/balakethelock/SuperWoW?tab=readme-ov-file#troubleshooting)
> quickly flashes on screen

> doesn't launch at all

This relates more to client mods, which will be covered in the next section. Client mods often inject code, which can be flagged by windows services as malicious, so Windows likes to stop them from running. This Data Execution Prevention setting needs to be disabled for your wow, but should still be enabled globally for security.
The easiest way to access this setting is to search `Advanced System Settings` in the search bar, click on `Settings` in the `performance` section, and then navigate to the `Data Execution Tab` at the top. The most secure setting would be to turn on for all programs, and make an exception for your `wow-tweaked.exe`.
[Screenshots](https://imgur.com/a/dep-data-execution-prevention-exception-L70Xeom)
NOTE: The exception setting needs to be re-applied if you ever move your wow install to another directory.

---

### 2-F. Popup on Launch from VanillaFixes
> DLL entry point returned an error (259) 

> Make sure you have a compatible game client 1.6-1.12.1

If it was working properly before it'll often work properly on 2nd try, or after a reboot. If the issue persists, check the antivirus to see if any of the client mod DLLs (nampower, vfpatcher, superwow, UnitXP_SP3) got flagged as malicious or quarantined.

---

### 2-G. Artifacts/Render Issues on custom races or back ported models
> Often impacts Custom Models, and HD patches

You need to enable the Vertex Animation Shaders option in video options, the client must be restarted afterward to take effect. [Video](https://youtu.be/7_3kaPjQn-Y) [Screenshots](https://imgur.com/a/7zQRxNW)

---

### 2-H. Interface never reloads
> /script ReloadUI() or /reload takes forever, or never completes
Most often I found this issue is caused by taking up too much of the addon space's memory. Only known solution is to reduce how much memory addons are using, disabling addons or replacing addons with leaner alteratives. This issue comes up most often with pfQuest, as it *may* ship with full local support - which loads all locals in memory. Be sure to download pfQuest from a releases tab instead.

---

## 3. CLIENT MODS

⚠️ Before using any client mods be sure to check your servers rules. These are detectable by the server, and any non-permitted modifications could result in ban. *AshenWoW*, *WallCraft*, and *Turtle WoW clones* are known to be lenient, where as *Kronos* has certain versions of these client mods whitelisted (such as SuperWoW).

Make sure you check the [2-E. Data Execution Prevention](#2-e-doesnt-launchquickly-flashes-on-screen----data-execution-prevention) section to verify you have a Data Execution Prevention exception in place for these client mods.

* **📝Note**: I've recently overhauled this section. There are many mods listed here, I've sorted them into: 
    - **Basics**: Many client mods will benefit, or require these
    - **Essential**: Most will benefit from these
    - **Niche Fixes**: You might not need these, some hardware configs might need it though
    - **Graphics**: Shaders, Morphing, TMOG, HD Pack Requirements
    - **Misc Features**: Random QOL, Lua extensions usually, an addon may require one of these, or may peak your interest as an addon developer.
---

### 3.1 Client Mod Installation Overview:
Client mods follow this basic structure, for the most part. There will usually be a DLL, and maybe an accompanying addon. 
* *Most* DLLs will be loaded with [VanillaFixes](https://github.com/hannesmann/vanillafixes/), added as an entry into the `dlls.txt` file 
  * Exceptions apply, DVXK's DLLs do not belong in `dlls.txt`.
* Some client mods come with an addon, more info on installing addons later in the [4. ADDONS](#4-addons-1) section below.

I've linked to the original repos for these client mods where possible. Some of these mods now link to alternate mirrors.
If any of the links to these client mods don't work be sure to check my [Vanilla WoW Client Mod Archive](https://github.com/tubtubs/VanillaWoWClientModBackup) for a mirror.

---

### 3.2 Basic Client Mods:

#### 3.2A [VanillaTweaks](https://github.com/tubtubs/vanilla-tweaks/releases/)
*VanillaTweaks* has some features in common with *SuperWoW*, but my fork doesn't touch these by default. This makes changes directly to the `wow.exe`, adding support for Farclip, frill distance, camera max distance, name player range, large address aware, camera skip glitch, blue moon and some other stuff. My fork allows custom glues to be loaded, useful for Login Manager (auto login) patches.

Simply extract the folder into your wow directory, and click and drag the WoW.exe ontop of VanillaTweaks.exe. This will create a new file `WoW_tweaked.exe` in the WoW folder. Run it from the command line for more options.

---

#### 3.2B [VanillaFixes](https://github.com/hannesmann/vanillafixes/releases)
This is the launcher that will load the dlls on run time. Extract the zip into your WoW folder.
In the WoW folder you should now have a `dlls.txt`, open it and add the DLLs you want loaded by it. Some are already listed at the top, like Nampower and SuperWoW. Here's an example of what I might end up adding to my `dlls.txt`. If you launch and one of your addons complains about a missing client mod try changing the order of dlls, putting it at the top, bottom, after something else. I haven't narrowed it down, but some client mods may wipe other client mods changes.
```
# should be more DLLs listed above
# Add your own DLLs below
ClassicAPI.dll
UnitXP_SP3.dll
VanillaHelpers.dll
perf_boost.dll
SaureksCloset.dll
worldmarkers.dll
customassets.dll
comfyatmos.dll
```
*Bonus*: Setting up a shortcut to WoW_Tweaked.exe for strict client checking servers
*NOTE: Technically the shortcut isn't necessary for Ashen WoW, but maybe for other servers*
*On Ashen you can rename your `wow.exe` to `wow.exe.old` then rename `wow_tweaked.exe` to `wow.exe`, then going forward use the launcher/loader `vanillafixes.exe` to start wow*
Next, make a shortcut to VanillaFixes.exe. 
First, right click on VanillaFixes.exe and click `Create Shortcut`. Right click on the new shortcut, and click properties. Add `WoW_Tweaked.exe` after the quotes to the `Target` field. Click Apply, and Okay. Example: [(screenshot)](https://imgur.com/a/vanillafixes-shortcut-auWrnQq)
If there's a cool Ashen Icon, you can download that. Click `Change Icon` in the properties window, then click browse  and navigate to the icon. Click Apply, then Okay. Feel free to click and drag the shortcut to your task bar, desktop, or whatever.

---

### 3.3 Essential Client Mods
#### 3.3A [NamPower](https://github.com/brues-code/nampower)
This mod is highly configurable, easing woes for casters with latency adding support for spell batching. Just extract the DLL into the same folder as your wow.exe
Also has an [addon](https://github.com/brues-code/NampowerSettings) to configure this mod in game with a menu opened from the minimap button. The addon allows visual indication of spell batching, with a movable icon (disabled by default). This can be installed manually (extract to `Interface/Addons` and rename the folder to `NampowerSettings`), or automatically using the git addon manager. More information in[4. ADDONS](#4-addons-1) section below.

---

#### 3.3B [SuperWoW](https://github.com/balakethelock/SuperWoW/releases)
This mod does a lot. It adds sparkles on herbs/mines/chests, autoloot, FOV slider, noise in background, and much more all configurable with the [addon](https://github.com/balakethelock/SuperAPI) minimap icon. It also provides extra functionality to [supported addons](https://turtle-wow.fandom.com/wiki/Addons#SuperWoW_Addons).
Download, extract, and drop the DLL into the WoW folder. SuperWoW's launcher isn't needed, and won't be used.
The MPQ patch is optional, but should be renamed `patch-S.MPQ` and moved to the `Data` folder in your wow directory if you're using it.
The [SuperAPI](https://github.com/balakethelock/SuperAPI) addon can be installed manually (extract to `Interface/Addons` and rename the folder to `SuperAPI`), or automatically using the git addon manager. More information in [4. ADDONS](#4-addons-1) section below.

---

#### 3.3C [ClassicAPI](https://github.com/brues-code/ClassicAPI)
This mod has become increasingly useful, and is required by many addons such as the current pfUI forks. It adds a massive amount of functionality to the lua api, an interact hotkey, and much much more. In particular, there's a [TwitchEmotes](https://github.com/brues-code/TwitchEmotes) addon that is very revoluationary, considering the vanilla client lacks the features out of the box to embed images in text.

---

#### 3.3D [UnitXP_SP3](https://codeberg.org/konaka/UnitXP_SP3/releases)
Offers some improvements to name plate clipping, combat text rendering, and offers a means to disable weather effects as well as some other features. It adds some new keybinds, and lua calls that can line of sight check, distance check, behind target check, and some tab targetting replacements that loop properly/differently. Read more about all the functionality [here](https://codeberg.org/konaka/UnitXP_SP3/wiki)
Extract the DLL into the WoW folder. You will also need to install the accompanying addon so that it can be configured in game from the minimap button. Extract the `UnitXP_SP3_Addon` folder to the `Interface/Addons` folder.

---

### 3.4 Niche Fixes
#### 3.4A [DXVK](https://github.com/doitsujin/dxvk/releases) 
DVXK is most useful for linux, and AMD graphics users though can offer improvements for many users. It improves graphical performance by converting DirectX 9 calls to Vulkan. It also provides some compatability for graphical mods, like reshade or ComfyAtmosphere.
There's a release of [VanillaFixes](https://github.com/hannesmann/vanillafixes/releases) that includes DVXK, or a more update to date version can be downloaded from the [github repository](https://github.com/doitsujin/dxvk/releases).
Simply extract, and copy the 32bit d3d9.dll and dxgi.dll to your WoW folder.

---

#### 3.4B [Vanilla MultiMonitor Fix](https://github.com/Mates1500/VanillaMultiMonitorFix/releases)
Fixes some issues that come with having multiple monitors of various resolutions. Linux users might prefer to set up virtual monitors in wine, or something of that sort.
To install, extract the zip. You'll need to set `VMMFix_preferred_monitor.txt's` contents to your desired WoW monitor's index, as shown by running `ShowAllDisplayDevices.exe`. 
It's automatically setup to be loaded by VanillaFixes in the `dlls.txt`, so you should immediately be good to go after modifying that txt.

---

#### 3.4C [WoWSilicon](https://wowsilicon.github.io/)
Offers improved performance and compatability for users on the newer archictecture macOS devices. Supports Vanilla, TBC, and WotLK

---

### 3.5 Graphical Client Mods

#### 3.5A [VanillaHelpers](https://github.com/isfir/VanillaHelpers)
Most notably useful/required for HD patches as it enhances memory/texture loading.
* Screenshots saved as jpegs 
* Lua functions for morphing/swapping display IDs and more. Check the [usage](https://github.com/isfir/VanillaHelpers?tab=readme-ov-file#usage) details for the lua here. Some addons take advantage of this mod's extended lua calls. For example, [MorphHelper](https://github.com/tubtubs/MorphHelper) adds a window and some slash commands for morphing.
* [MinimapTracking](https://github.com/isfir/MinimapTracking) addon as well

Download the `VanillaHelpers.dll` and place it in the WoW folder. This will need to be loaded by VanillaFixes, which is covered next.

---

#### 3.5B [SaureksCloset](https://github.com/mu-arch/SaureksCloset)
Local transmog, character race change/customization. Customizable sheathes, visible bags, player physics, hair with hats and more to come.

📝NOTE: Requires VanillaHelpers.

---

#### 3.5C [ComfyAtmoshere](https://github.com/aloofbit/comfyatmosphere)
Offers many configurable improvements to lighting, fog, shadows, sun rays, water, and more. Comes with an addon to configure it in game. Actively in development, performance may vary.

📝NOTE: Requires DVXK. 

---


#### 3.5D [Lexara](https://github.com/xnobus/lexara112)
Provides HD support for fonts to 1.12.1. Developped for turtle wow, but should work in default vanilla. SuperWoW3.0 may be bringing some improvements to font rendering as well, however.

---

### 3.6 Misc Features Client Mods

#### 3.6A [Weapon Draw Mod](https://github.com/celguar/weapon-draw-mod/releases)
Fixes for other players weapon draw/hide animations.

---

#### 3.6B [WeirdUtils](https://codeberg.org/MarcelineVQ/WeirdUtils)
There are lots of dlls to pick from, any that you decide to use must be added to `dlls.txt` in the next step. `weirdutils.dll/weirdutils_noperf.dll` includes all of them, but there are some that should be skipped so I recommend picking and choosing individual dlls.
Recommended:
* `pngscreenshots.dll` - Saves screenshots as PNG without frame drop. Controlled via `screenshotQuality` CVAR. Possibly higher quality than vanillaHelpers jpeg screenshots
    * `/script SetCVar("screenshotQuality", "6")` -- set compression level (1 = fast, 9 = smallest, default 6)
    * `/script SetCVar("screenshotQuality", "0")` -- disable PNG, use original TGA format
    * Not sure how it loads with VanillaHelpers jpeg screenshots
* `weirdperformance.dll` - Includes many interface, and math based performance boosts 
  * Not sure how it loads with perfboost
* `worldmarkers.dll` - Adds lua functions for placing cataclysm style world raid markers. 
    * Commands are: `/worldmarker 1` or `/wm 1`, `/wm 5 target` where target can be other unittokens like player/mouseover. `/clearworldmarker` to remove all, or `/cwm 1` to remove a specific one.

Optional:
* `bigcursor.dll` - Very nice for users with large monitors. DVXK can increase cursor size too
* `clickthrough.dll` - SuperWoW already includes this functionality, though this implementation is  smarter though and doesn't require disabling to target corpses. Seems to target objects through NPCs though, rather odd.
* `customassets.dll` - Allows loading loose assets, and oddly named patches from Data folder. Eg: `patch-12.mpq` or `patch-lewd.mpq`, `Data/Character/Troll/Female/TrollFemale.m2` Not totally necessary, but could be convenient.
* `logsessions.dll` - Could be useful for parsers. See readme for more info

Skip: 
- ~~`healtextfix.dll` - Fixes the bug in SuperWoW that shows hex values in healing floating combat text~~ SuperWoW updates should address this now
- ~~`minimapicons.dll` - Adds TBC/Wotlk style minimap tracking for NPCs. Gathering and hunter tracking supported. Adds an addon into the list, can be enabled/disabled.~~ 
    - VanillaHelpers external addon seems to work better imo
- `transmogfix.dll` - not useful outside of TurtleWoW
- `weirdutils.dll/weirdutils_noperf.dll` - I suggest picking and choosing others, these include all/most of the other's features

---

#### 3.6C [GudaIO](https://github.com/vatichild/GudaIO)
Might be turtle wow exclusive, needs testing. Allows sharing info between accounts, and some other UI tweaks.
Has some companion addons to take advantage of it
* [GudaPlates](https://github.com/vatichild/)
* [Guda](https://github.com/vatichild/Guda)

---

#### 3.6D [VanillaMinimapTracking](https://github.com/brues-code/VanillaMinimapTracking)
Adds custom blip icons to the minimap in WoW 1.12.1. Uses an injected DLL, and addon.

---

#### 3.6E [Reliquary](https://github.com/The-Kludge-Bureau/Reliquary)
Would recommend if you have any addons in mind that require it.
DBC lookup LUA libraries, seems to work fine in 1.12.1. Doesn't support all DBC though, a replacement may be around the corner.
Spell DBCs, and Item, Map info and other DBC info may be retrievable from other mods like Nampower or ClassicAPI though.

---

#### 3.6F [HearthDB](https://github.com/The-Kludge-Bureau/HearthDB)
SQLite database lookups from lua, untested. Could be useful for managing larger data sets outside of the lua environment.
No known addons use this mod though.

### 3.7 Optimization Client Mods

#### 3.7A [PerfBoost (Mirror)](https://github.com/tubtubs/VanillaWoWClientModBackup/tree/main/ClientMods/perf_boost) [Original Repo (dead)](https://gitea.com/avitasia/perf_boost)
This mod has many options and keybind toggles for when and what to hide/cull from rendering (players, units, corpses, spell effects). Just extract the DLL into the same folder as your wow.exe.
Also has an [addon](https://github.com/tubtubs/VanillaWoWClientModBackup/raw/refs/heads/main/ClientMods/perf_boost/perf_boost%20addon.zip) to configure this mod in game with a menu opened from the minimap button. This  can be installed manually (extract to `Interface/Addons` and rename the folder to `PerfBoostSettings`), or automatically using the git addon manager. More information in [4. ADDONS](#4-addons-1) section below.

---

### 3.8 Honorable Mention (Deprecated, or have Issues)
#### 3.8A [Interact](https://github.com/luskanek/Interact)
- 📝Replaced by ClassicAPI's interact hotkey

Allows you to bind a key which you can then use to interact with the world around you. Can pick herbs, mine, or loot, skin, and talk to NPCs without using the mouse to target. Will be particularly helpful for people playing on steam decks, or gamepads/controllers.
Extract the entire zip to the same folder as your `wow.exe`, including the interface folder. You should enable this addon in game, and add the dll to the `dlls.txt`, which is coming up.

---

#### 3.8B [WoWTurbo](https://github.com/athei/wow-mods)
- 📝Known issues with ClassicAPI

Very ambitious client mod, however it isn't easy to recommend right now. It offers a wide variety of performance bonuses, obsoleting UnitXP_SP3 and weirdutil's performance mods. It aims to provide support for Nampower/SuperWoW which seems good, however I noticed it causes some issues with ClassicAPI. In particular, the image insertion in text strings (ex: gold, silver, copper icons in newer pfUI builds) doesn't seem to work.

---

#### 3.8C [Turtle ENB](https://www.nexusmods.com/worldofwarcraft/mods/887)
- Prefer to use ComfyAtmosphere

Shader config using ENBSeries. ComfyAtmosphere is probably the superior option, allowing before configuration.

📝NOTE:***Replaces*** DVXK

---

## 4. ADDONS
### 4-A. Manual Installation
Addons should be extracted to the `Interface/Addons` folder in the WoW folder. If these folders don't exist, create them. If your addon isn't working, check that following is in place:
* The folder for the addon is named the same as the .toc file inside. (EG: `Interface\Addons\EmoteButtons` with `EmoteButtons.toc` inside)
* If there is no .toc file inside the addon folder, your addon may be in a deeper folder.
* If you're downloading from github, you'll likely need to remove the `-master` from the folder name, or just use the automated steps below.

---

### 4-B. Automated Installation - [GitAddonsManager](https://gitlab.com/woblight/GitAddonsManager/-/releases)
Simply download it and extract it to it's own folder. EG: `WoW/GitAddonsManager`
Run `GitAddonsManager.exe` and point it to your addons directory (`WoW/Interface/Addons` in the WoW folder). If the `Interface/Addons` folders don't exist, create them. 
Click the + button near the top left and paste in a github/gitlab link and it will install automatically, renaming or moving folders as needed.
This manager can also update addons.

* [Snapjaw](https://github.com/refaim/snapjaw) is also an option for those looking for a CLI addon manager

---

### 4-C. Setting up Addons in game
After logging in to your account, click the `Addons` button in the bottom left of the character selection screen.
Check off the boxes for the addons you'd like to enable/disable. In the upper right hand of the window set your addon memory to 0 (for no limit) or some high value like 256.
When configuring addons in game be sure to logout once you've made changes to ensure they save. If your client crashes, or your disconnect your settings will be lost.

If you're running into issues with addons, feel free to reach out in the #💾-addons-help channel. Someone may be able to help you out

---

### 4-D. Recommended Addons
Moved big addon list [here](Addons.md)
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
* [TubsAddonList](Addons.md)
* [Everlook](https://forum.everlook.org/t/list-of-github-addons/18)
* [Github Big Repo of Addons](https://github.com/ericraio/vanilla-wow-addons/)
* [TurtleWoW](https://turtle-wow.fandom.com/wiki/Addons#Full_Addons_List)
* [TurtleWoW - SuperWoW Compatible Addons](https://turtle-wow.fandom.com/wiki/Addons#SuperWoW_Addons)

---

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

---

### 5.1 Graphic Patches
####  [TBC Texture Pack](https://mega.nz/file/4YtVlBZL#lwFFaaDEauWIZd0sW53gz8J0dyo_EhmnSsRvaclRwpA)
* Credit: [Finsternis](https://web.archive.org/web/20210925024810/https://model-changing.net/forums/topic/1744-environment-and-city-textures-author-finsternis/?tab=comments#comment-8540)

It replaces some vanilla textures mostly for buildings and ground with TBC textures.

---

#### [Project Reforged (HD Patch)](https://projectreforged.github.io/vanilla/)
I haven't tested this much personally. Check compatability before using any other patches with this one, it bundles many other patches. *Must* install VanillaHelpers for this patch to work properly.
⚠️ *Known to cause crashes on Wallcraft* ⚠️

---

#### [Blood Mod](https://drive.google.com/file/d/1dtNAsN4DbB05ZRO7jVWt6gfDe79pxeDW/view)
* Credit: [Ported by Vidooo @ TurtleWoW](https://forum.turtlecraft.gg/viewtopic.php?t=10934), originally for [WOTLK](https://www.youtube.com/watch?v=RFXzQbEK2vc)

Just download and extract to the `Data` folder in your Wallcraft folder. This is called `Patch-Y.mpq` which shouldn't conflict with any other patches. Note, it might cause poor performance during raids.

---

#### [Fog Pushback Patch](https://drive.google.com/file/d/14aHvyfr_ACL-UURbNa_fXRPcfQZoIw8n/)
* Credit: [Vidooo @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?t=10982)

Pushes back Vanilla's view distance fog, drastically increasing view distance. Use /console farclip at your own risk, vanilla does not render extremely high farclip distances with this mod too well. 
eg: `/console farclip 1000`

---

#### [Pretty Night Sky](https://drive.google.com/file/d/1qu99ZS-SQFfTtYodBmZWYiHmxL8QtUY4/)
* Credit: [Vidooo @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?p=70273)

> The modded sky is only visible after 11:00pm server time when the unmodded stars regularly become available to see.

---

#### Darker Nights
* Credit: Brotalnia (Vanilla), [Elrena(Wallcraft/Wotlk)](https://www.wowmodding.net/files/file/2-darker-nights-cata/)
* [Vanilla](https://www.ownedcore.com/forums/world-of-warcraft/world-of-warcraft-model-editing/599581-dark-nights-mod-vanilla-1-12-1-a.html)
* [Wallcraft](https://www.mediafire.com/file/enxkrjin7x4j9x8/Wotlk_Dark_Nights.zip)

You just need to move this .mpq file to the `Data` folder.

---

#### [Intra's Water Patch](https://discord.com/channels/407664041016688662/1264693803395059742)
Imo the lighting isnt as good and its very transparent, but the animation looks very pretty.
Could look into modding lightingparams.dbc to make it less transparent.
[Mirror Link](https://www.mediafire.com/file/nlq456dkmmmkcym/patch-W.mpq/file)

---

#### [Paladin Mount Reskin](https://www.mediafire.com/file/7r6fy8bncmvv7e4/Red_and_White_Paladin_Mount_Barding.zip/file)
* By Kazgrim

---

Adds Red or White barding to paladin mounts. [Screenshots](https://imgur.com/a/S4CeHn1)

#### [Nercomancer Mod](https://github.com/IgnatiousTX/NecroModTurtleWoW/releases/tag/tag1)
* Credit: Ignatious

Replaces Imp, Voidwalker, Succubus and Felhunter models with Floating Skull, Skeletal Warrior, ghost, and Skeletam Mage including some voicelines. Developed for TurtleWoW.

---

### 5.2 Sound/Music Patches

#### Old World Music Rescore
* Credit: Ported by Tubs, originally for WOTLK by Leeviathan 
* [Vanilla Version](https://www.mediafire.com/file/m0m5xrg9qsqu4pp/Vanilla_OldWorld_Rescore.zip/file)
* [Wallcraft Version](https://www.mediafire.com/file/017h0k7sgdlwlg4/Wallcraft_OldWorld_Rescore.zip/file)

This is a custom ported music pack from future expansions. Tuned for Vanilla/Wallcraft.

---

#### [WarlockMutedDemons](https://github.com/spzilyk/Warlock-Muted-Demons)
Replaces warlock minions voice lines with blank files. Just download and extract

---

#### [NoErrorSounds](https://github.com/Macumbafeh/NoErrorSounds/)
Disables error sounds, in particular the spell fizzles when spamming.
Download and extract to the `Sound` folder to the same folder as your wow.exe

---

#### [FishPing](https://github.com/notsureawake/FishPing)
Makes the sound when a fish is on the line a lot more noticable. Adapted from another expansion, using new path but same sound.
Download and extract to the `Sound` folder to the same folder as your wow.exe

---

### 5.3 Glues/Custom UI Patches

#### [ComfyLogin](https://github.com/aloofbit/comfylogin)
Offers some bugfixes over Turtle-Autologin, though requires it's own DLL injection. It saves credentials for your account, and allows re-arranging charcaters on the selection screen. Will require the glues/custom UI change offered by [VanillaTweaks](https://github.com/tubtubs/vanilla-tweaks/releases/). The instructions don't mention any specific steps to ensure credentials are encrypted, but be wary sharing your WoW folder.
* Add the .dll to your dlls.txt, to be loaded by [VanillaFixes](##32b-vanillafixes)
* Add the MPQ to the data folder

___

#### [WC3 Cursors](https://www.mediafire.com/file/wb1l7gg0hpp0vz5/Cursor-Mod.rar/file)
* Credit: [Shlendrian @ TurtleWoW forums](https://forum.turtlecraft.gg/viewtopic.php?p=66202)
> Copied from Forum Post:
> Made a little Warcraft 3 Cursor Interface Addon, should go well with Fiur's Warcraft 3 UI.
> Please follow Readme.txt Instructions for proper Installation.

---

### Other Patches
* [More Sound Mods](https://turtle-wow.fandom.com/wiki/Sound_Mods)
* [Turtle WoW Client Mods](https://turtle-wow.fandom.com/wiki/Client_Mods) - Many of these are designed for turtle wow, but you might have success using some here.

---

### Deprecated Patches
#### [Classic-Snowfall](https://github.com/Linae-Kronos/Classic-Snowfall)
Something about keybinds firing on "Key up" instead of "Key down", its an improvement I suppose.
If you use pfUI's actionbars, simply enable the option "Actionbar -> General -> Trigger Actions On Key Down". 
If you're not using pfUI's actionbars, then install the [Classic-Snowfall](https://github.com/Linae-Kronos/Classic-Snowfall) addon.

#### [Turtle-AutoLogin](https://github.com/MarcelineVQ/turtle-autologin)
This patch adds a login manager to the login screen, saving credentials. Requires SuperWoW and Nampower.
⚠️*WARNING:*⚠️ By default this mod stores locally, and doesn't encrypt credentials! Be sure to follow [these steps](https://github.com/MarcelineVQ/turtle-autologin) to create an environment variable, and enable encryption on the login screen. Logins are saved to `Imports/logins.txt` where you can check that they're being encrypted. Be wary if sharing your wow folder.
To install just extract to the main folder, will place the files needed in `Data/Interface/GlueXML`.
Will require the glues/custom UI change offered by [VanillaTweaks](https://github.com/tubtubs/vanilla-tweaks/releases/)


---

## 6. FAQ
* I don't have a threat meter to recommend. Consult your raid leader, or fellow raiders for a tested, trusted meter.
* [VanillaHelpers64](https://github.com/paokkerkir/VanillaHelpers64/releases) - Probably unstable, haven't tried it. Could hep reduce memory pressure with HD patches though.
* [GudaIO](https://github.com/vatichild/GudaIO) Still looking into it. Limited used for it's own addons?
TODO:
