# Compiling Your Code

## How to Compile

**GUI:** Click **Compile** in Build tab  
  
**CLI:** `mod_utility.exe compile [PROJECT]`

## Incremental Compilation
By default, it only recompiles changed files. Build cache tracks:
- File modification times
- Compiler flags changed
- Headers changed

**Force full rebuild:**
- GUI: Edit->Clean Project, then Compile
- CLI:
```bash
mod_utility.exe clean [PROJECT]
mod_utility.exe compile [PROJECT]
```

## Compiler Flags

### Optimization Levels
- O0 No optimization (fastest compile, largest code)  
- Os **Optimize for size** (recommended for mods)  
- O1 Basic optimization  
- O2 Moderate optimization  
- O3 Aggressive optimization  

**Set in GUI:** Build tab->Compiler Flags

## Compilers used by each platform

### GameCube/Wii (PowerPC)
- **Compiler:** `powerpc-eabi-gcc`
- **Endian:** Big-endian

### PS2 (MIPS R5900)
- **Compiler:** `mips64r5900el-ps2-elf-gcc`
- **Endian:** Little-endian

### PS1 (MIPS I)
- **Compiler:** `mipsel-unknown-elf-gcc`
- **Endian:** Little-endian

## Build Artifacts

Generated files in `.config/output/`:
- `*.o` - Object files (one per source file)
- `*.elf` - Linked mod executable (with debug symbols)
- `*.bin` - Raw binary (for injection)
- `*.map` - Symbol map (symbol addresses)

## Tips for size
- Use `-Os` optimization
- Do not use standard library
- Reuse game functions
