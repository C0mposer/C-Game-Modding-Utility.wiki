## Complete Project Structure

When you create a new project, this is the folder structure that gets generated:

```
MyProject/
├── MyProject.modproj           # Project configuration file
├── src/                        # C/C++ source files
├── asm/                        # Assembly files
├── include/                    # Header files
├── symbols/                    # Symbol definition files
└── .config/                    # Internal configuration
```

## Core Files

### .modproj File
Stores thee entire project configuration in JSON format

**Contains:**
- Build version
- Code cave definitions 
- Hook definitions
- Binary patches
- Compiler flags
- Platform settings
- etc

**Example:**
```json
{
  "project_name": "MyProject",
  "platform": "gamecube",
  "build_versions": {
    "NTSC-U": {
      "game_id": "GM8E01",
      "code_caves": [...],
      "hooks": [...],
      "active": true
    }
  }
}
```

**When to edit:**
- Usually edited through the GUI
- Advanced users can manually edit if they want to avoid using the GUI

## Source Code Folders

### src/
**Purpose:** Contains all your C/C++ mod code

**Common files:**
- `main.c` - Entry point, contains `ModMain()` function by default

### include/
**Purpose:** Header files (.h) for declarations

**Key file: symbols.h**
Used to declare in game symbols (variables & functions)
```c
// Declare in-game variables
extern short player_health;
extern int player_coins;

// Declare in-game functions
extern void DrawText(char* text, int x, int y);
extern int GetCompletionPercent(void);
```

### asm/
**Purpose:** Assembly (.s) files for hooks and low-level code

**Auto-generated files:**
- `AutoHook_<BUILD>.s` - Generated when you Auto-Detect a hook

**Manual assembly files:**
- Custom hooks you write
- Low-level optimizations
- Architecture-specific code

**Example hook:**
```asm
# myhook.s
.set noreorder
j ModMain
nop
```

### symbols/
**Purpose:** Define memory addresses for in-game symbols

**File naming:**
- `DEFAULT.txt` - Default build version
- `NTSC.txt` - NTSC specific symbols
- `PAL.txt` - PAL specific symbols
- Matches build version names in your project

**Syntax:**
```c
// Variables
player_health = 0x8080DD84;
player_coins = 0x8080DD86;

// Functions
DrawText = 0x80048250;
LoadLevel = 0x800501C0;
```

**Tips:**
- One symbol per line
- Organize by category (variables, functions, etc.)
- Comments with `/* */` are supported, but '//' comments are NOT supported

## Build Output Folders

### build/
**Purpose:** This gets generated when you build an ISO or xdelta file.

### .config/
**Purpose:** Internal utility configuration and caches

**Subfolders:**

#### game_files/
- Extracted game ISO contents
- Used for ISO rebuilding

#### output/
- Intermediate compilation files (.o -> .elf -> .bin)

**Note:** This folder is managed by the utility. Don't manually edit unless you know what you're doing.

## Multi-Build Projects

When you have multiple build versions (NTSC, PAL, etc.), your project structure expands:

```
MyProject/
├── symbols/
│   ├── NTSC.txt            # NTSC version symbols
│   ├── PAL.txt             # European symbols
│   └── J.txt          # Japanese symbols
├── asm/
│   ├── AutoHook_NTSC.s     # Auto-hooks for NTSC version
│   ├── AutoHook_PAL.s      # Auto-hooks for PAL version
│   └── AutoHook_J.s   # Auto-hooks for JP version
└── .config/
    └── game_files/
        ├── NTSC-U/          # Extracted US game
        ├── PAL/             # Extracted PAL game
        └── J/               # Extracted JP game
```

**See:** [Multi-Build Support](Multi-Build-Support) for details

### Version Control
If using Git:
```gitignore
# .gitignore
build/
.config/
```

**Do commit:**
- Source code (`src/`, `include/`, `asm/`)
- Symbols (`symbols/`)
- Project config (`.modproj`)

**Don't commit:**
- Build artifacts (.config/)
- Extracted game files (.config/game_files)
- Modded Game ISOs (build/)