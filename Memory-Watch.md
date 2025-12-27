The **Memory Watch** window lets you monitor and edit memory values in real-time while your game is running in an emulator.  
  
It is not as comprehensive as most emulator memory watches or cheat engine, but it has a few unique features.  

**Open:** Tools->Memory Watch

## Emulator Connection
You must first connect to an emulator:

1. Launch your game in the emulator
2. Click **Scan for emulators...**
3. Select your emulator from dropdown
4. Click Connect

**Supported emulators:**
- Dolphin (GC/Wii)
- PCSX2 (PS2)
- DuckStation (PS1)
- BizHawk 2.6.1 (PS1)
- Mednafen 1.29/1.31 (PS1)

## Manual Watch Tab
Add memory addresses manually to watch in real-time.

### Adding a Watch

1. Enter **memory address** (e.g., `0x80045ABC`)
2. Select **data type** from dropdown:
   - **s8/u8** - 1 byte signed/unsigned
   - **s16/u16** - 2 bytes signed/unsigned
   - **s32/u32** - 4 bytes signed/unsigned
   - **float** - 4 byte floating point
   - **rgb/bgr** - 3 byte color (no alpha)
   - **rgba/bgra** - 4 byte color (with alpha)
3. Enter **name** (optional)
4. Click **Add Watch**

The value will appear in the table and update continuously.

### Editing Values

**Quick edit:**
1. Click **+** or **-** buttons to increment/decrement by 1

**Full edit:**
1. Click **Edit** button on a watch
2. For **numeric types**: Enter new value in dialog
3. For **color types**: Use color picker to select RGB values
4. Click **OK** to write to memory

## Symbols Tab

Load symbols from your project's memory map to watch variables by name.  
  
This can be quite useful, because it not only shows every in-game symbol you've added to your project, it also shows  
global variables from your mod code.

### Loading Symbols

1. Click **Load Symbols from Map** button
3. Symbols appear in the table

### Filtering Symbols

Use the **filter dropdown** to show:
- **All** - Show all symbols
- **Game** - Show only original game symbols
- **Mod** - Show only your mod's symbols

Use the **search box** to find symbols by name.
