## Interactive Mode
If you put the project name as the only argument with no other commands, it will open the CLI in **Interactive Mode**.  
  
This is the simplest way to use the CLI
```bash
mod_utility.exe [PROJECT]
```
  
This will allow you to choose which actions to preform, until you close out of the CLI.
```bash
Select Command:
  [1] compile         - Compile project sources (default)
  [2] build           - Full build (compile + ISO)
  [3] inject          - Inject into running emulator
  [4] xdelta          - Generate xdelta patch
  [5] clean           - Clean build artifacts
  [6] validate        - Validate project setup
  [7] list-builds     - List build versions
  [8] set-build       - Switch build version
  [9] info            - Show project information
  [10] exit            - Exit modtool

Enter number (1-10), 'exit', or press Enter for compile: 
```

```bash
mod_utility.exe [COMMAND] [OPTIONS]
```
## Explicit Commands
You can also run a single command, like so:  
```bash
mod_utility.exe [COMMAND] [PROJECT] <optional_args>
```

### --help
Show command help.

```bash
mod_utility.exe --help
```

### compile
Compile C/C++ sources.

```bash
mod_utility.exe compile [PROJECT] [OPTIONS]
```

**Options:**
- `--build=<VERSION>` - Build version

**Examples:**
```bash
mod_utility.exe compile MyProject
mod_utility.exe compile MyProject --build=NTSC
```

### build
Full build: compile + patch + ISO build.

```bash
mod_utility.exe build [PROJECT] [OPTIONS]
```

**Options:**
- `--build=<VERSION>` - Build version

**Examples:**
```bash
mod_utility.exe build MyProject
mod_utility.exe build MyProject --build=NTSC
```

### inject
Inject to running emulator.

```bash
mod_utility.exe inject [PROJECT] [EMULATOR]
```

**Emulators:** `dolphin`, `pcsx2`, `duckstation`, `bizhawk`, `mednafen`  
  
**Options:**
- `--build=<VERSION>` - Build version


**Examples:**
```bash
mod_utility.exe inject MyProject dolphin
mod_utility.exe inject MyProject dolphin --build=NTSC
mod_utility.exe inject MyProject pcsx2
```

### xdelta
Generate xdelta patch.

```bash
mod_utility.exe xdelta [PROJECT]
```

**Options:**
- `--build=<VERSION>` - Build version

**Examples:**
```bash
mod_utility.exe xdelta MyProject
mod_utility.exe xdelta MyProject --build=NTSC
```

### clean
Remove build artifacts.

```bash
mod_utility.exe clean [PROJECT]
```

### info
Display project information.

```bash
mod_utility.exe info [PROJECT]
```
