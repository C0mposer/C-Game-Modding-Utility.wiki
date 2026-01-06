# C Hook Macros

Use C macros to automatically generate hooks

## Available Macros

```c
// types.h

// MIPS (PS1, PS2, N64)
J_HOOK(address)       // Jump hook
JAL_HOOK(address)     // Call hook

// PowerPC (GC, Wii)
B_HOOK(address)       // Branch hook
BL_HOOK(address)      // Call hook
```

## Basic Usage

```c
#include <types.h>

// Hook at address 0x80045670
J_HOOK(0x80045670)
void SomeFunction(void) {
    player_health = player_max_health;
}
```

**What happens:**
1. The utility finds the `J_HOOK` macro
2. Generates `asm/AutoHook_DEFAULT.s` with:
```asm
.set noreorder
j SomeFunction
```
3. Links automatically during compilation

## Multiple Hooks

```c
// Hook rendering
J_HOOK(0x80045670)
void RenderHook(void) {
    DrawCustomUI();
}

// Hook level load
JAL_HOOK(0x80052000)
void LevelLoadHook(void) {
    ReplacedFunc();

    ReadCustomTextures();
}
```
  
Each macro generates its own hook  
  
## Hook Types

### Call Hooks (JAL_HOOK / BL_HOOK)
It's important to know that when you replace a JAL/BL, if you want the functionality of the replaced function to not change, you must call the original function as part of your hooked function.

### Jump Hooks (J_HOOK / B_HOOK)
**Use for:**
- Hooking a jr ra/br
- Replacing entire functions

## How it compiles
- Recreated each build to detect  changes
- Cleaned up automatically
