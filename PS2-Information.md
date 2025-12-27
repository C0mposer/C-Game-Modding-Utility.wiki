# PS2 Modding Information

Platform-specific tips and knowledge for modding PlayStation 2 games.

---

## Kernel Memory Areas (Available in ALL Games)

The PS2 kernel RAM provides large areas of unused memory perfect for codecaves.

**Range:** `0x00080000` - `0x000FFFFF`
**Total Size:** 0x80000 byes of free kernel RAM

### Recommended Safe Range
Even though technically the entirety of that range is free, it's recommended to only use this range  
  
**Start:** `0x000A0000`
**End:** `0x000FFFFF`
  
- Avoids all known cheat device conflicts (GameShark/Action Replay uses the 0x00080000 area)
  
Anything 0x000A0000 and onwards is pretty much fully safe, and is still a large area.  
---
## Using Kernel RAM for Codecaves
1. **[Create binary file on disk](https://github.com/C0mposer/C-Game-Modding-Utility/wiki/Injection-Types)** with your code
2. **Load at runtime** using CD loading functions
---
## PS2 BIOS Syscalls
**Full reference:**  
[PS2 Syscalls Documentation](https://www.psdevwiki.com/ps2/Syscalls)

### Example: _print Syscall
```asm
.set noreorder

.global _print
.type _print, @function
_print:
    li $v1, 0x75  # Syscall number for print
    syscall
    jr $ra
    nop
```
---
