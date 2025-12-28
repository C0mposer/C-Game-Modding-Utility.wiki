# GUI Overview
## Startup Window

When you first launch the utility, you'll see the startup window:
**Options:**
- **Create New Project** - Start a fresh mod project
- **Load Existing Project** - Open a `.modproj` file
- **Recent Projects** - Quick access to recent projects

### Menu Bar

**File:**
- Save Project
- Open Project
- Close Project

**Edit:**
- Rename Project
- Clean Build - Removes any build artifacts. (Useful if any get corrupted)


**Tools:**
- Assembly Viewer - View your disassembled mod code after it's been compiled to machine code
- Hex Differ - View the game files you've changed in a hex view
- Codecave Finder - Automate the process of finding padding bytes, and debug strings, to repurpose as codecaves
- Verification Tools - Verify that codecaves you have selected are actually untouched by the game, and verify that The memory address->file address offset is correct. 
- Memory Watch - Simple memory watch that automatically connects to [supported emulators.](https://github.com/C0mposer/C-Game-Modding-Utility?tab=readme-ov-file#supported-emulators) Lets you add watch's manually, or view all mod symbols.

**Text Editors**
- Open in VSCode - Opens project in VSCode, and generates tasks to compile, build, inject, etc
- Open in Zed - Opens project in Zed, and generates tasks to compile, build, inject, etc
- Open in Sublime - Opens project in Sublime, and generates tasks to compile, build, inject, etc
- Open in Notepad++ - Opens project in Notepad++, and generates .bat files to compile, build, inject, etc

## Tab Overview

### 1. Basic Settings
Interface for managing Build Versions, and their symbols files.

### 2. Game Files to Inject Into
Interface for managing which files from the game you'd like to inject code into. (See: [Disk files VS External Files](https://github.com/C0mposer/C-Game-Modding-Utility/wiki/Disk-File-VS-External-File))

### 3. Modifications
Interface for managing your codecaves, hooks, and binary patches.


### 4. Build Project
Interface for compilation, building, injection, and cheat code generation.
