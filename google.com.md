## Overview  
This utility currently doesn't have the ability to extract or rebuild Wii ISO images, so you will have to use dolphin to extract the game to a folder, and then select the main.dol executable manually.
## Extracting Game ISO
First, right click your game of choice in the game list in dolphin and choose **Properties**  
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/3c18e6bc-1a56-4878-b194-12d499a29adb)  

Then, scroll all the way to the right to the Filesystem tab and right click the Disk and choose **Extract Entire Disk**  
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/20929add-dc81-4d11-88c2-cc9863baa3fe)  
You will then choose a folder to extract the game contents to.

Now inside of the folder you chose you will have a **sys/** folder, with a **main.dol** file. This is the main executable. This is what you choose as the main executable in the utility.

## Rebuilding
Once you have a compiled your mod, you can build a patched version of **main.dol**. Once you have built it, you can replace the original main.dol in the folder you extracted, with the patched **main.dol** you just built. Make sure it is named the same.  
You should now be able to launch this folder as a game, by simply dragging main.dol onto the dolphin window.   
You can also rebuild to an ISO if you select the main.dol in the main dolphin window, and choose **Convert to File**

## Auto Hook for Wii
The utility tries to automatically find osSleepThread in the chosen Wii game to hook into.

It works in most cases, however in *some* cases, the game may not have this exact function, or it may be loaded into multiple locations. In any case where the auto hook doesn't work, you can manually find one instead.
