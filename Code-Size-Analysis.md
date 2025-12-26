
After compiling, you may see a "Code Size Analysis" dropdown. This tracks how much space your mod code is taking up in your codecave(s)

[Screenshot: Code size progress bars]

## What Affects Code Size

**Increases size:**
- String literals (`"text"`)
- Large arrays/structs
- Unoptimized code (`-O0`)
- Inline functions (duplicated code)

**Reduces size:**
- `-Os` optimization flag
- Reusing game functions

## Reducing Code Size

### 1. Use `-Os` Optimization

**In GUI:** Build → Advanced → Optimization: Size

**In CLI:** `mod_utility.exe compile --optimize=s`

**Typical savings:** 20-40% smaller code

### 3. Avoid Standard Library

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

### 4. Minimize String Literals

**Bad:**
```c
DrawText("Very long string that takes up lots of space", 10, 10);
```

**Better:**
```c
DrawText("Short", 10, 10);
```

### 5. Use Smaller Data Types

**Instead of:**
```c
int enabled = 1;  // 4 bytes
```

**Use:**
```c
char enabled = 1;  // 1 byte
```

## Multiple Codecaves

Split code across caves if one is too small:

**Example:**
```
MainCave (2 KB):
  - main.c
  - player.c

OtherCave (1 KB):
  - cheats.c
  - cosmetics.c
```