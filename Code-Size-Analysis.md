
After compiling, you may see a "Code Size Analysis" dropdown. This tracks how much space your mod code is taking up in your codecave(s)  
   
This is based on the "Size of Region" field you have defined for each codecave. If you didn't put a size, you wont see it in the size analysis.  

[Screenshot: Code size progress bars]

## What Affects Code Size

**Increases size:**
- String literals (`"text"`)
- Large arrays/structs
- Unoptimized code (`-O0`)
- Inline functions (duplicated code)

### Avoid Standard Library

**Instead of:**
```c
#include <stdio.h>
printf("Score: %d", score);
```

**Use game functions:**
```c
extern void DrawText(char* text, int x, int y);
DrawText("Score: 100", 10, 10);
```
Often time, even including just 1 standard library function will fill up an entire codecave. Look for these functions in your game, to reuse them, since it probably has what you're looking for already!

## Multiple Codecaves

Split code across caves if one is too small:

**Example:**
```
MainCave:
  - main.c
  - player.c

OtherCave:
  - cheats.c
  - cosmetics.c
```