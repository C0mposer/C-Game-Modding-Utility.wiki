The Runtime Verification tools connect to a running emulator, to help you check 2 things:
- A. Verify codecaves are never written to, and are safe to use 
- B. Verify that file offsets from memory addresses are correct.

To open the Runtime Verification tools, click **Tools->Runtime Verification**

## Emulator Connection

Before using any verification features, you must connect to a running emulator with your game loaded.
  
1. Click "**Refresh**" to scan for running emulators
2. Select the emulator from the dropdown
3. Click "**Connect**"
  
Once connected, you can use both verification tabs.

## Codecave Verification Tab

The Codecave Verification tab monitors your codecaves during gameplay to detect if the game writes to them. This helps confirm whether a codecave is truly unused and safe to use.

### How to use Codecave Verification
1. Click "**Start Monitoring**" to begin watching all codecaves
2. Play your game normally - move around, play through levels, etc
3. If any codecave is written to, you'll get an instant alert with the exact memory address that was modified
4. Click "**Stop Monitoring**" when done

**Method 2: Fill with Test Bytes**
1. Click "**Fill with Test Bytes**" to write 0xAA to all codecaves
2. Play your game
3. If the game crashes or exhibits strange behavior, the codecave may not be safe to use

If a codecave gets written to during monitoring, it means the game is actively using that memory region.  
Some writes may only happen in specific game states (menus, certain levels, etc.) - test thoroughly
  
If you conclude a codecave is not safe to use, find a different one, and repeat these tests.

## Offset Verification Tab

The Offset Verification tab helps you find when sections of game files get loaded into memory, and verify that your existing configurations are correct. It works in both directions.  
  
Most of the time the utility will determine where files are loaded into memory through [section maps](), but it's not perfect, so this is a nice tool to have.

### How to use Offset Verification

The tool has two search modes:

**Mode 1: Memory to File (Find File Offset)**
Use this to find where memory data exists in the game file.

1. Select item type: **Codecave**, **Hook**, or **Manual Memory Address**
2. Click "**Verify / Find File Offset**"
3. The tool will:
   - Read data from memory, and the file
   - Search all game files for the pattern
   - Show you the correct file offset

### When to use Offset Verification

**Use this tool when:**
- Your game doesn't have a section map, or known file offset
- Your mod works when injecting into an emulator, but not when building an ISO
- The game crashes and you suspect incorrect memory addresses/file addresses
