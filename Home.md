# Welcome to the KSP-RO-Booster-Landing wiki!  

This wiki is here to show you how to install everything that is required for this kOS script to work.

The demo of this script is shown here: [youtu.be/eNQj1K0Kuhc](https://youtu.be/eNQj1K0Kuhc)

The new landing logic (already included in the download) is shown on these two videos:

[youtu.be/j4bmUj-o00c](https://youtu.be/j4bmUj-o00c)

[youtu.be/xCsHwycX4Zo](https://youtu.be/xCsHwycX4Zo)

You will need to install the following mods:
* RealismOverhaul (with all of its dependencies)
* kOS (obviously)
* Launchers Pack
 * Custom configs originally created by [ReventonHawx](http://forum.kerbalspaceprogram.com/index.php?/profile/34140-reventonhawx/) and edited by me are included in the "Required files" folder. Once you installed Launchers Pack, just merge the GameData folder I provided with your KSP/GameData folder.
* Kerbal Reusability Expansion
* Trajectories

I modified the craft files provided by Launchers pack because Kerbal Reusability Expansion's Legs and Gridfins work a lot better and also added some dummy payload to Falcon 9. The S1 file is just a first stage alone that I used for testing suicide(ish) burn so I'm providing it in case you want to play with it yourself. Both files should have boot files and name tags already set up. "boot" and "libs" folders should be placed in the Ships/Script directory.

The code is unfortunately not commented that well but I'll be updating it again quite soon so I'll fix that part as well. Another thing to mention is that second stage script included is only really supposed to start the engine and point in the prograde direction. I'll make it work with the [PEGAS launch script](https://github.com/Noiredd/PEGAS) when I rewrite the code.

In the mean time, feel free to play with this and let me know if you have any questions or if something doesn't work as it should. This could be done via GitHub Issues.