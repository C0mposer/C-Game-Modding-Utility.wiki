## Multi Patch ASM
Multi Patch ASM files allow you to hook/patch multiple different places in 1 ASM file. This is useful if you want to make a lot of small changes, but don't want separate hooks/files for each one.

## Examples
```asm
.memaddr 0x80123456          # Main exe by default, find file address automatically
nop

.memaddr 0x80123456
.file other.bin              # Explicit game file, find file address automatically
nop

.memaddr 0x80123456
.file other.bin
.fileaddr 0x1234             # Explicit game file, explicit file address
nop
```

## How to use 
In **Modifications->Hooks** click Import Multi-Patch, and choose the asm file that has any of the directives listed above.  
  
If detected, it will automatically create an asm file for each one.  
  
It checks for changes on each compile, and edits/deletes/creates new asm files each time to reflect those changes.