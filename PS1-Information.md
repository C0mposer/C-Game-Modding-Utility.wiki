# PS1 Information

Platform-specific tips and knowledge for modding PlayStation 1 games.

---

## PS1 Template

When creating a new PS1 project, the utility prompts you to apply the **PS1 Template**. This template automatically sets up:

**What it creates:**
- **PS1 Header codecave** (~0x750 bytes at `0x8000B0B8`)
- **Auto-detected hook**
- **syscalls.s** - Assembly file with BIOS syscall for printf
- **main.c** - Hello World example using `printf_syscall`
  
This template gets you up and running immediately. No manual codecave/hook setup needed  
  
Keep in mind, the 0x750 byte codecave isn't very big, big is great for a starting point.
  
## Free Memory Regions

### PS1 Header Area (Available in ALL Games)

**Memory Address:** `0x8000B0B8`
**File Address:** `0x48` (in SCUS/SCES/SLUS executable)
**Size:** ~`0x750` bytes
  
- Free space in the PS1 system header
- Gets loaded into RAM automatically with the executable
- Available in **every PS1 game**
- Good for small mods
  
This is what the PS1 template uses.
  
---

### Kernel Memory Areas

There are a few free areas in the Kernel area of memory.  
  
Keep in mind, these area's do not automatically load any files into them.  
If you want to use this area as a codecave, you must [create a new file on the disk](Injection-Types)  
and manually load it into memory at the correct location.
  

#### Kernel Area 1
**Start:** `0x8000A000`
**End:** `0x8000B900`
**Size:** `0x1900` (~6.2 KB)

#### Kernel Area 2
**Start:** `0x8000C000`
**End:** `0x8000DF00`
**Size:** `0x1F00` (~7.7 KB)

#### Kernel Area 3
**Start:** `0x8000E400`
**End:** `0x80010000`
**Size:** `0x1C00` (~7 KB)

**How to use kernel areas:**
1. **Create binary file on disk** with your code
2. **Load at runtime** using CD loading functions
---

## Using Syscalls in Your Code

**Full list:** See [PSX documentation](https://psx-spx.consoledev.net/kernelbios/#bios-function-summary)

**Pattern for A-table functions (0xA0):**
```asm
.set noreorder

.global my_syscall_name
.type my_syscall_name, @function
my_syscall_name:
    li    $t2, 0xA0      # A-table syscall
    jr    $t2
    li    $t1, 0xXX      # Replace XX with function number
```

**Pattern for B-table functions (0xB0):**
```asm
.set noreorder

.global my_syscall_name
.type my_syscall_name, @function
my_syscall_name:
    li    $t2, 0xB0      # B-table syscall
    jr    $t2
    li    $t1, 0xXX      # Replace XX with function number
```
  
Here is an example with the **printf** syscall:
```asm
.set noreorder

.global printf_syscall
.type printf_syscall, @function
printf_syscall:
    li    $t2, 0xA0  # A0 means this is an A function
    jr    $t2
    li    $t1, 0x3F  # 3F is the function number for printf
```

---

## Loading files from the CD into memory
TODO

## Useful resources
[PS1 BIOS Documentation](https://psx-spx.consoledev.net/kernelbios/)
[PSYQ Library Reference](https://psx.arthus.net/sdk/Psy-Q/DOCS/LIBREF46.PDF)
