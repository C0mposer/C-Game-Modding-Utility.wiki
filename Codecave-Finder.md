The Codecave Finder, makes finding areas in game files to repurpose for mod code, much easier.
  
To open the Codecave Finder, click **Tools->Codecave Finder**  
  
There are 2 tabs you'll see, which are different strategies for finding codecaves.

## Debug String Finder
The Debug String Finder scans a chosen file for strings that contain common debug keywords & identifiers.

### How to use Debug String Finder
- 1. Select which game file you'd like to scan (main executable by default)  
- 2. Click "**Scan for Debug Strings**"
- 3. Review the largest results
- 4. Click "**View Strings**" to see all the strings in a group. Ensure they **are infact** debug/error strings
- 5. Click "**Add as Cave**" to use that region as a codecave

#### Warning about Debug String Finder
Sometimes, things that appear like debug strings are actually required to keep the game stable. If you encounter issues, try a different section as a codecave.

## Padding Finder
The padding finder scans a chosen file for a continuous group of padding bytes (0x00).  
  
### How to use Padding Finder
- 1. Select which game file you'd like to scan (main executable by default)  
- 2. Choose a minimum size (150 by default)
- 3. Click "**Scan for Padding**"
- 4. Look for through the results, and choose one to add as a codecave
- 5. Make sure that the result you choose has a memory address associated with it.
- 6. Click "*Add as Codecave**" To use that region as a codecave

#### Warning about Padding Finder
The padding finder is not a perfect solution. A sequence of 0x00 bytes in a game file isn't always the best way to find a codecave:
- 1. It could be written to/read from in memory, even if in the file it is all 0's. Ensure that the memory region isn't being used at runtime with the built-in [Verfication Tools](Verification-Tools), or manually check it in a memory viewer
- 2. The section of 0x00 bytes in the file may not be loaded into memory at all.
