# **What you’ll need:**



* A copy of Delphis_Main.bnk located in \romfs\Data\StreamingAssets\Audio\GeneratedSoundBanks\Switch of the latest BDSP Update, NOT Base game, unless you’re planning to play without the Update installed 
    * If you’re planning to play with another mod, check whether it uses an edited Delphis_Main.bnk and copy/edit that one
* [Wwise Version 2019.2.8.7432](https://www.audiokinetic.com/en/products/wwise/) (needed for WwiseCLI.exe, newer versions don’t have this) – download and install Audiokinetic Launcher, navigate to Wwise tab, select All + 2019.2.8.7432 under Install New Version
* [RingingBloom](https://github.com/Silvris/RingingBloom)
* [Audacity](https://www.audacityteam.org/)
* A Hex Editor with the capacity to search for Signed Int 32 Numeric values, and preferably a colored bookmarking feature (I use [ImHex](https://imhex.werwolv.net/) which is free)


# **Before starting**

Dump your game files and make a copy to use for LayeredFS.

Locate the track you want to replace with [this Track ID list](https://luminescent.team/rom-hacking/audio/labels) and note it down.