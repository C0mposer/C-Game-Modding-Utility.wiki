
With different Build Versions, you can make a mod for multiple game versions in a single project.  
***ex: PS2_NTSC, PS2_PAL, Gamecube_NTSC, etc.***
   
Or, you might just want different build version for the same game version!  
***ex: Debug_Build, Full_Release_Build, etc***  

Different game versions require:
- **Different memory addresses** for symbols
- **Different compilers & tools** (if different console platform)

## Creating New Build Versions
Basic Settings->Add New Build Version

[Screenshot]

**Example builds:**
- `NTSC` - North American version
- `PAL` - European version
- `GC_NTSC` - Gamecube North American Version

## Build-Specific Files

Each build usually has its own:

### 1. Symbol Files
```
symbols/
├── PS2_NTSC.txt  # PS2 US addresses
├── PS2_PAL.txt   # PS2 PAL addresses
└── GC_NTSC.txt   # GameCube US addresses
```

**Example difference:**
```c
// PS2_NTSC.txt
player_health = 0x8080DD84;

// PS2_PAL.txt
player_health = 0x8080EE94;  // Different address!
```

### 2. Auto-Hook Files
```
asm/
├── AutoHook_PS2_NTSC.s
├── AutoHook_PS2_PAL.s
└── AutoHook_GC_NTSC.s
```
Generated automatically when selected.

### 3. Extracted ISOs
```
.config/game_files/
├── NTSC-U/
├── PAL/
└── NTSC-J/
```

## Shared Files & Symbols
If the new build version is the same game version on the same platform, you can make it share game files, and symbols files.  
You can either:  
A. Duplicate your original build version  
B. When adding a new build version, you can choose a build version to "Share Game Files" with  

## Switching Active Build
In the Basic Settings tab, your Build Versions will be listed at the top to select from.  
  
If compiling/building with the CLI, you can specify a build version with --build=<BUILD_VERSION>  

## Conditional Compilation
When compiling, the current build version & the current platform gets passed as a preprocessor #define in a few different ways.  
  
These are the different ways you can check the current build version or platform in your code:  
A. Check the build name:  
```c
void ModMain()
{
    #if NTSC
        printf("Mod for NTSC version!\n");
    #elif PAL
        printf("Mod for PAL version!\n");

    // OR

    #if BUILD_NAME == NTSC
        printf("Mod for NTSC version!\n");
    #elif BUILD_NAME == PAL
        printf("Mod for PAL version!\n");
}
```
B. Check the build index  
```c  
void ModMain()
{
    #if BUILD == 0
        printf("Mod for NTSC version!\n");
    #elif BUILD == 1
        printf("Mod for PAL version!\n");
}
```
C. Check the platform name  
```c
void ModMain()
{
    #if PS2
        printf("Mod for PS2 version!\n");
    #elif GAMECUBE
        printf("Mod for GAMECUBE version!\n");

    // OR

    #if PLATFORM == PS2
        printf("Mod for PS2 version!\n");
    #elif PLATFORM == GAMECUBE
        printf("Mod for GAMECUBE version!\n");
}
```

