The Codecave Finder, makes finding areas in game files to repurpose for mod code, much easier.
  
To open the Codecave Finder, click **Tools->Codecave Finder**  
  
There are 2 tabs you'll see, which are different strategies for finding codecaves.

## Padding finder
The padding finder scans a chosen file, for a continuous group of padding bytes (0x00).  
  
### How to use Padding Finder
- 1. Select which file you'd like to scan for a codecave in (main executable by default)  
- 2. Choose a minimum size (150 by default)
- 3. Click "**Scan for Padding**"
- 4. Look for through the results, and choose one to add as a codecave
- 5. Make sure that the result you choose has a memory address associated with it.

#### Warning about Padding Finder
The padding finder is not a perfect solution. A sequence of 0x00 bytes in a game file isn't always the best way to find a codecave:
- 1. It could be written to/read from in memory, even if in the file it is all 0's. Ensure that the memory region isn't being used at runtime, with the built-in [Verfication Tools](Verification-Tools), or manually check it in a memory viewer
- 2. The section of 0x00 bytes in the file may not be loaded into memory at all.
