## Overview
This tutorial will guide you through creating your first mod from start to finish. By the end, you'll have a working mod that gives the player infinite health in your game of choice.

## Step 1: Create Your Project

1. Launch `mod_utility.exe`
2. Click **"Create New Project"**
3. Enter project name: `MyFirstMod`
4. Choose your platform (PS1, PS2, GameCube, or Wii)

[Screenshot: Project creation dialog]

## Step 2: Extract Your Game ISO
1. Click **"Extract ISO"**
2. Browse to your game's ISO file
3. Wait for extraction (might take some time)

[Screenshot: ISO extraction progress]

- Files are stored in `.config/game_files/`

## Step 3: Find a Code Cave

### What is a Code Cave?
A code cave is free space in the game's memory where we can place our mod code. Common sources:
- Debug strings
- Unused debug code
- Padding bytes (0x00 bytes)

### Auto-Detect Codecave (Easy Method)
1. Go to **Modifications->Code Injection** tab
2. Click **"Find Codecave from Debug Strings"**
3. You'll be presented with a list of string groups that might be debug strings. You can view the strings in the group by clicking "View Strings".  
4. Look through a few different potential groups, and find one you are confident are just debug strings
5. Click **"Add Codecave"**

[Screenshot: Codecave Finder showing results]

### Manually find Codecave
[Manually find codecave](google.com)

## Step 4: Set Up a Hook

### What is a Hook?
A hook redirects game code to run your mod code. We want to hook a function that runs every frame so our mod is always active.

### Method 1: Auto-Detect Hook (Easy)

**In GUI:**
1. Go to **Modifications->Hook Injection** tab
2. Click **"Auto-Detect Hook"**
3. The utility will search for common every-frame function patterns
4. Select a hook from the results (first one most reliable)
5. Click **"Use Hook"**

[Screenshot: Auto-detected hooks]

### Method 2: Manually Finding a Hook
[Manually find a hook](google.com)

This simple hook jumps to your `ModMain()` function in C.

## Step 5: Find Game Symbols

Now you'll need to find the player's health variable in the game's memory.

### Tools You'll Need
- **PS1:** BizHawk or DuckStation (with memory search)
- **PS2:** Cheat Engine or PCSX2 debugger
- **GC/Wii:** Dolphin Memory Engine

### Finding Player Health
[Finding variables via memory searching](google.com)

### Document the Symbol

**In `symbols/default_build.txt`:**
```c
// Player Stats
player_health = 0x8080DD84;
```

**In `include/symbols.h`:**
```c
#ifndef SYMBOLS_H
#define SYMBOLS_H

// Player Stats
extern short player_health;
#endif
```

**Note:** The type (`short`, `int`, `char`) must match the game's data type:
- 1 byte = `char`
- 2 bytes = `short`
- 4 bytes = `int`

## Step 6: Write Your First Mod

Now we write C code to give infinite health!

### Create `src/main.c`:

```c
#include <symbols.h>

// This function runs every frame (hooked by our hook)
void ModMain(void) {
        player_health = 100;
    }
}
```

## Step 7: Compile Your Mod

### Using GUI:
1. Click **"Compile"** in the Build tab
2. Watch the output for errors

[Screenshot: Successful compilation]

### Using CLI:
```bash
mod_utility.exe compile MyFirstMod
```

### Common Errors:

**"Symbol not found: player_health"**
- Check `symbols/default_build.txt` has the definition
- Check `include/symbols.h` has the declaration
- Make sure you `#include <symbols.h>`

**"Code size overflow"**
- Your code is too big for the codecave
- Find a larger codecave, or optimize your code
- See [Code Size Optimization](Code-Size-Optimization)

## Step 8: Test with Emulator Injection

Instead of rebuilding the entire ISO, we can inject directly into a running emulator to test the mod quickly!

### Setup:
1. Launch your emulator (Dolphin, PCSX2, DuckStation, etc.)
2. Load the original gameplay
3. Get to gameplay (where you can see health)

### Inject:

**In GUI:**
1. Click **"Inject into [Emulator Name]"** in Build tab
2. The utility finds the running emulator
3. Your mod is injected into RAM instantly
4. Test in-game!

**In CLI:**
```bash
mod_utility.exe inject MyFirstMod dolphin
# Or: duckstation, pcsx2, etc.
```

[Screenshot: Successful injection notification]

## Step 9: Build Final ISO

Once your mod works perfectly:

**In GUI:**
1. Go to **Build** tab
2. Click **"Build ISO"**
3. Wait some time
4. Find your modded ISO in the build/ folder

**In CLI:**
```bash
mod_utility.exe build MyFirstMod
```

## Step 10: Share Your Mod
### Create xdelta Patch

**In GUI:**
1. Go to **Build** tab
2. Click **"Build ISO"** *Must do before generating xdelta patch*
2. Click **"Generate xdelta Patch"**

**In CLI:**
```bash
mod_utility.exe xdelta MyFirstMod
```
### Learn More:
- **[Finding Game Symbols](Finding-Game-Symbols)**
- **[Hook Types Explained](Hook-Types)**
- **[Calling In-Game Functions](Calling-In-Game-Functions)**
- **[Example Mods](Example-Health-Mod)** - See more examples

### Advanced Features:
- **[Multi-Build Support](Multi-Build-Support)** - Support multiple game versions
- **[Memory Watch](Memory-Watch)** - Debug in real-time

## Troubleshooting

### Game crashes
- Codecave might overlap with used code. Try a different codecave

### Mod doesn't do anything
- Verify symbol address is correct
- Check symbol type matches (short vs int)
