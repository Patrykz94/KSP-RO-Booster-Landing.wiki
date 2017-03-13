# Welcome to the KSP-RO-Booster-Landing wiki!  

This wiki is here to show you how to install everything that is required for this kOS script to work.

The demo of this script is shown here: [https://youtu.be/eNQj1K0Kuhc](https://youtu.be/eNQj1K0Kuhc)

You will need to install the following mods:
* RealismOverhaul (with all of its dependencies)
 * RealismOverhaul itself can be downloaded from here: https://github.com/KSP-RO/RealismOverhaul/releases
 * The list of dependencies and links to them can be found in a spreadsheet from this post: [https://github.com/KSP-RO/RealismOverhaul/issues/1436#issuecomment-272291544](https://github.com/KSP-RO/RealismOverhaul/issues/1436#issuecomment-272291544)
* kOS (obviously)
* Launchers Pack
 * Custom configs originally created by [ReventonHawx](http://forum.kerbalspaceprogram.com/index.php?/profile/34140-reventonhawx/) and edited by me are included in the "Required files" folder. Once you installed Launchers Pack, just merge the GameData folder I provided with your KSP/GameData folder.
* Kerbal Reusability Expansion
* Trajectories

I modified the craft files provided by Launchers pack because Kerbal Reusability Expansion's Legs and Gridfins work a lot better and also added some dummy payload to Falcon 9. The S1 file is just a first stage alone that I used for testing suicide(ish) burn so I'm providing it in case you want to play with it yourself. Both files should have boot files and name tags already set up (I hope KSP works this way, I didn't really check that). "boot" and "libs" folders should be placed in the Ships/Script directory.

The code is unfortunately not commented that well but I'll be probably updating it again quite soon so I'll try to fix that part as well. Another thing to mention is that you'll need to make the second stage script yourself as the one included is only really supposed to start the engine and point in the prograde direction.

In the mean time, feel free to play with this and let me know if you have any questions or if something doesn't work as it should. This could be done via Issues.