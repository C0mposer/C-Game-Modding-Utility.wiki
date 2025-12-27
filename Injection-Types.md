When creating a codecave, you'll see "Injection Type" with 3 options:
- A. Inject into existing file
- B. Create new file on disk
- C. Memory only

## Inject Into Existing File

**Most common.** Patches your code directly into a chosen game file.  
  
You'll use this, when you want to inject code into a file that gets loaded into memory

## Create New File On Disk

Creates a new file that contains the code for that codecave. Gets added to the disk during the ISO rebuild.  
  
You still choose a memory address, because it assumes you will load this file from the disk into memory eventually.

**Use when:**
- You want to load code from the disk into a free memory location, or one of the many [free kernal spaces](), depending on the platform.
- You want to load different code into the same codecave dynamically depending on different situations. (Overlay code)

## Memory Only

Only works with injecting into emulator RAM, and cheatcode generation.  
  
Memory Only modifications **do not get included during ISO rebuilds.**

**Use when:**
- Testing certain memory areas on emulator
- Using extended memory regions only available on emulator
- Only plan on releasing mod as cheat code
