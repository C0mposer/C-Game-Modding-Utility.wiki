This utility automates the process of rebuilding game images for all supported platforms, thanks to the [bundled tools](https://github.com/C0mposer/C-Game-Modding-Utility?tab=readme-ov-file#bundled-tools--special-thanks)  
  
**GUI:**
To build your mod as an ISO, simply hit the "Build ISO" button, in the Build tab.  
  
**CLI:**:  
`mod_utility.exe build MyProject` (*the `build` command in the CLI, automatically compiles beforehand as well*)

## Output Location
```
projects/MyProject/build/ModdedGame_<BUILD_VERSION>.iso
```

## Platform-Specific Tools
### PlayStation 1
**Tool:** mkpsxiso
- Rebuilds .bin/.cue format

### PlayStation 2
**Tool:** Ps2IsoTools
- Rebuilds .iso format

### GameCube
**Tool:** gc_fst
- Rebuilds FST (filesystem)
- Supports .iso, .gcm, .ciso formats

### Wii
**Tool:** Wiimms ISO Tools (wit)
- Rebuilds .iso, .wbfs, .ciso formats

## Adding New Files
Instead of injecting code into an existing file, you can choose to create a new file on the disk, that will be included when the ISO is rebuild.  
  
When creating a codecave, under "Injection Type" choose "Create new file on disk".  
It's recommended to give the file a fully uppercase name, with no spaces (ex: EXTRA_CODE.BIN)