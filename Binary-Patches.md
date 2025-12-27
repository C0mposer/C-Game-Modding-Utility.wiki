# Binary Patches

Binary patches allow you to inject **any file** directly into a game file at any location.  
This is useful for replacing raw data like textures, strings, models, or making small hex edits.

## What Are Binary Patches?

Unlike C/C++ injection which compiles code, binary patches take any file you choose (textures, data, hex edits) and write them directly into game files at specified locations.

---

## When to Use Binary Patches
- **Replacing textures/images**
- **Changing strings**
- **Hex edits**

## Creating Binary Patches

Open **Modifications->Binary Patch Injection**

**Step 1: Create Binary Patch**
**Step 2: Add Binary Files**
- 1. Click **Add Binary File**
- 2. Select your file(s) to inject

**Step 3: Configure Target**
- 1. **Game File to Inject Into:** Choose target file from dropdown
- 2. **Address in Memory:** Where to inject (e.g., `0x80045000`)
- 3. **Address in File:** Auto-calculated or manual

**Step 4: Save**

**File formats:**
- Any file type works (`.bin`, `.bmp`, `.txt`, etc.)
- Game must understand the data in the file