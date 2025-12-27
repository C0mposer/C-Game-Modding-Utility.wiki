Understanding the difference between **memory addresses** and **file address** is important.

## The Basic Concept

**Memory Address:** Where code/data is loaded in RAM when the game runs  
  
**File Address:** Where code/data is stored in the game file on disk  
  
**File Offset:** The ***difference*** between the memory address, and file address.  
This is usually automatically calculated through the game's Section Map.  

## Section Maps
The utility tries to **automatically builds a section map** when you load a game file:

1. Parses your game's executable (DOL, ELF, etc)
2. Identifies all sections (.text, .data, etc.)
3. Stores their file offsets and memory addresses
4. Calculates the offset difference for each section

***Usually*, you don't have to calculate manually.** The utility will find the file address, as long as you check the  
**Auto-Calculate from Offset** checkbox, in any of the Modification tabs.

---

## Sections Explained
| **.text** | - This is where the game's code/functions lives. You're not silly for thinking .text is a strange name for this, I agree :)
| **.data** | - Initialized global variables
| **.rodata** | - Read-only data. String constants, lookup tables, const variables, etc.
| **.bss** | - Uninitialized global variables

Each section can have it's own file address -> memory address mapping.
