# Symbols 
Symbols are variables & functions from within the game. You can use these symbols from within your mod code. 

## Finding symbols
You can use memory searching tools in combination with debugging emulators and decompilation tools like Ghidra in order to find game symbols. You can interact with these symbols in your code in a few different ways:

# Methods of Interacting with Symbols

## Symbols file (Preferred)
Inside of your project folder you should have a **symbols/** folder. Inside of it, there should 1 or more symbols files. The default is **"DEFAULT.txt"** These files gets passed to the linker. This is where you can manually define symbols with their memory addresses, to be assessable as extern variables/functions in your C/C++ code. This is what an example symbols file could look like:
```
/* Variables */
coins = 0x8080DD84;
lives = 0x8080DD86;
jump_height = 0x8080DD00;
player_position = 0x8080DC00;

/* Functions */
ReturnCompletionPercentage = 0x800501C0;
DrawText = 0x80048250;
```

Once you have defined symbols, you can declare them in a header file (**symbols.h** by default) like so:
```c
typedef struct Vec3
{
    int x, y, z;
}Vec3;

// Variables
extern short coins; 	 	
extern short lives; 	 	
extern int jump_height;	
extern Vec3 player_position;   

// Functions
extern int ReturnCompletionPercentage(void); 	 	
extern void DrawText(char* text_string, int x, int y);

```
Once you declare the symbols as **extern** variables/functions you can use them in your code like any other variable/function:
```c
void ModMain(void) 
{
    int percentage = ReturnCompletionPercentage();
    if (percentage >= 50)
    {
        lives = 99;
        jump_height *= 2;
        DrawText("Mod Activated!", 10, 30);
    }
    return;
}
```

## Directly using a pointer
If you want to avoid passing symbols to the linker to use symbols in your codebase, you can create pointers that contain the memory addresses to the symbols you want to use, and dereference to get to the data.
```c
typedef struct Vec3
{
    int x, y, z;
}Vec3;

//In Game Variables
short* coins_ptr = 0x8080DD84; 	 
short* lives_ptr = 0x8080DD86; 	 	
int* jump_height_ptr = 0x8080DD00;	
Vec3* player_position_ptr = 0x8080DC00;  

//In Game Functions
int (*ReturnCompletionPercentage_ptr)(void) = 0x800501C0; 
void (*DrawText_ptr)(char* text_string, int x, int y) = 0x80048250;
```

Once you have created pointers that point to the variables/functions you can use them in your code by dereferencing them:
```c
//Mod Code
void CustomFunction(void) 
{
    int (*percentage_ptr) = (*ReturnCompletionPercentage)();
    if ((*percentage_ptr) >= 50)
    {
        (*lives_ptr) = 99;
        (*jump_height_ptr) *= 2;
        (*DrawText_ptr)("Mod Activated!", 10, 30);
    }
    return;
}
```
This approach has a few downsides: 
- A. You need to dereference the symbols each time, and if the symbol itself is a pointer, you'd have to dereference twice. It can get messy. 
- B. It makes declaring function symbols trickier. 
- C. It makes managing multi-build projects harder, as you'd have to use preprocessor defines for each build version symbol address.
  
In my opinion, I'd avoid using this approach unless you're just quickly trying to test something.