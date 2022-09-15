## These settings should help your game run smoother if you're experiencing troubles with low FPS or lag. These should also help with people who are having some trouble just loading into the pack. If these do not help, either you do not have enough RAM allocated or your hardware is just not strong enough to run BaerCraft. *_see disclaimer at the bottom_

BaerCraft does not take all that many resources to run (when comparing to other modpacks), but sometimes certain PCs will need a little extra love to get things running and playable.

Below I've included 2 files. For them to work you **MUST HAVE OPTIFINE HD U G8 INSTALLED IN THE BAERCRAFT PROFILE,** or else these settings will not apply. These settings should help, as they should take a decent amount of stress of your CPU and GPU allowing for more smooth gameplay.


### *Where do I put these 2 files?* -

You need to drop `options.txt` **AND** `optionsof.txt` directly inside of your BaerCraft profile. If you have launched the game, the `options.txt` file should already exist, but if you haven't installed OptiFine, the `optionsof.txt` will not exist yet.

The install location should be `Users -> username -> curseforge -> minecraft -> Instances -> BaerCraft`. Then just simply drag and drop those 2 files into the profile. You can also locate the profile's folder more easily by right clicking the profile and selecting "Open Folder",


You can adjust the settings like the maximum FPS limit, and a few other things, but if you were having trouble running it before, I would suggest not touching very much. Additionally, I suggest turning on "Render Regeions" **ONLY** if you **DO NOT** have an integrated GPU. Most of the time, this is the case for laptops. That's why I did not enable it myself, as most of the time, people who have trouble running the pack are the ones who use laptops.

The render regions option can be found here: `Video Settings -> Performance... -> Render Regions`


The smooth FPS option from OptiFine can actually cause your frames to become worse. I suggest turning this option to `true` for a few minutes to see how your FPS is, then changing it back to `false`. Run that for a few minutes as well, then compare the results. I actually gained 20+ frames from turning this option to `false`, and noticed a bit less sudden frame drops and stutters.

The option smooth FPS option can be found here `Video Settings -> Performance... -> Smooth FPS`


### Downloads:

This is the optimized Minecraft options file - [options.txt](https://github.com/antibang/BaerCraft/files/9100601/options.txt)

This is OptiFine's options file. This is the most important - [optionsof.txt](https://github.com/antibang/BaerCraft/files/9100602/optionsof.txt)



### JVM Arguments & Aikars Recommended Flags:

I've heard that Java arguments affect servers the most, blah blah blah or whatever, *however* from my experience and research, it can benefit the client just as much as well. These are the most known JVM arguments for Minecraft, and I think this can help people run my modpack, *especially* if you're running BaerCraft on CurseForge or any other third-party launcher.

`-XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:G1ReservePercent=20 -XX:+DisableExplicitGC -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1MixedGCLiveThresholdPercent=90 -XX:+AlwaysPreTouch -XX:+ParallelRefProcEnabled -XX:G1HeapRegionSize=8M -XX:+UseG1GC -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=true -Daikars.new.flags=true -XX:+PerfDisableSharedMem`

This should not harm your PC/server, but just to be sure, you may need to tweak them to your server's or PC's need. Please monitor your PC's or server's resources just to be sure that it's not doing anything *funky.* Though, I can assure you that these are completely fine.

**Here's a link explaining the arguments and a few other JVM related things -** https://aikar.co/mcflags.html


###### *You are fully responsible for any wear and tear on your PC components (though, you would have to really mess something up for this to happen with only the Minecraft and OptiFine options files, so don't worry). These settings I included will not harm your PC, however please monitor your computer's processes, memory, GPU, and temperatures while you're testing any type of settings.