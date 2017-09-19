# Contents

This mod consists of 
- one DLL ("FoodPack.dll") implementing the game logic
- one Unity AssetBundle ("food-pack.unity3d") containing the model and other graphical assets.
- one Wwise SoundBank ("food-pack.bnk") containing the audio assets.

All of these are required!

> ### Note:
> For this mod I'm trying a new way of packaging things, hoping this will make installing it easier:
All files are provided as one zip file ("FoodPack-[version].zip"), containing the right files in the right structure. That zip only needs to be extracted into the "mods" folder.
> 
> I'm also providing a zip with all the dependencies ("FoodPack-with-dependencies-[version].zip"). This file contains everything from the zip file above, plus all of the mods FoodPack depends on in the correct version.

The current version of both zip files can always be found under [Releases](https://github.com/WulfMarius/Food-Pack/releases/latest)

# ModLoader

Using this mod requires the [ModLoader](https://github.com/zeobviouslyfakeacc/ModLoaderInstaller) (or a similar tool) for injection into the game. Install it according to its instructions before installing this mod.

# Prerequisites

> ### Note:
> If you are installing "FoodPack-with-dependencies" you don't need to install these prerequistes and can skip this step.

This mod uses other infrastructure mods for proper integration. These need to be installed as well.
- AssetLoader, [version 1.0.2](https://github.com/WulfMarius/AssetLoader/releases/tag/1.0.2)
- ModComponent, [version 1.0.5](https://github.com/WulfMarius/ModComponent/releases/tag/1.0.5) (both DLLs!)

### DeveloperConsole
If you want / need to spawn food items manually, you will also want [DeveloperConsole](https://github.com/FINDarkside/TLD-Developer-Console), but this is not a strict requirement.

# Installation

* Copy "FoodPack-[version].zip" or "FoodPack-with-dependencies-[version].zip" into the "mods" folder (if you're using ModLoader).
* Unpack the zip file into this folder.
* Delete the zip file.

When done, your "mods" folder should contain this

![files](https://raw.githubusercontent.com/WulfMarius/Food-Pack/master/Images/files.jpg)

> ### Note:
> If you need more help finding the right files and folders to copy them to, try this [tutorial](https://github.com/WulfMarius/ModComponent/wiki/Installing-a-Mod).
