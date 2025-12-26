## Global Options

```bash
mod_utility.exe [COMMAND] [OPTIONS]
```

**Global flags:**
- `-v, --verbose` - Detailed output
- `-q, --quiet` - Suppress non-error output
- `--no-color` - Disable color output
- `--help` - Show help

## Commands

### help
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
mod_utility.exe compile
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
mod_utility.exe build
mod_utility.exe build MyProject
mod_utility.exe build MyProject --build=NTSC
```

### inject
Inject to running emulator.

```bash
mod_utility.exe inject [PROJECT] [EMULATOR]
```

**Emulators:** `dolphin`, `pcsx2`, `duckstation`, `bizhawk`, `mednafen`



**Examples:**
```bash
mod_utility.exe inject MyProject dolphin
mod_utility.exe inject MyProject pcsx2
```

### xdelta
Generate xdelta patch.

```bash
mod_utility.exe xdelta [PROJECT]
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