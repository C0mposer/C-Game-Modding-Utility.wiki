xdelta patches are an extremely common way to distribute mods.  

They're legal since they contain only what was modified, and usually are very small.

## Creating Patches

**GUI:**  
- Build tab → **Generate xdelta Patch**  

**CLI:**
```bash
mod_utility.exe xdelta MyProject
```

**Output:**
```
projects/MyProject/build/ModdedGame_<BUILD_NAME>.xdelta
```

## Applying Patches

People who download your xdelta patch can patch their game using a variety of tools, but there are some popular ones online:

https://kotcrab.github.io/xdelta-wasm/  
https://www.romhacking.net/patch/  
https://hack64.net/tools/patcher.php  
