# Symbols 
Symbols are in game variables that you want to use, and in game functions you want to call. You can use memory seraching tools similar to Cheat Engine, in combination with debugging emulators and decompilation tools like Ghidra in order to find in game symbols. You can interact with these symbols in your code in a few different ways:

# Methods of Interacting with Symbols

## Using the **in_game** shortcut
You can interact with in game variables and functions by simply declaring them with **in_game** before the type and name. You must then put the symbols in game memory address as a comment
```c
typedef struct Vec3
{
    int x, y, z;
}Vec3;

//In Game Variables
in_game short coins; 	 	//0x8080DD84
in_game short lives; 	 	//0x8080DD86
in_game int jump_height;	//0x8080DD00
in_game int current_items[20];  //0x8080DA00
in_game Vec3 player_position;   //0x8080DC00

//In Game Functions
in_game int ReturnCompletionPercentage(void); 	 	//0x800501C0
in_game void DrawText(char* text_string, int x, int y); //0x80048250

```
*Note that you MUST put the memory address of the symbol as a // comment next to the declaration. in_game is not a real keyword, just a shortcut i've added to avoid adding symbols manually*

Once you declare the symbols as **in_game** variables/functions with their memory address in a **//** comment, you can use them in your code like any other variable/function:
```c
//Mod Code
void CustomFunction(void) 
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

This **in_game** method is a really just a shortcut I have added for this next method

## Manually defining the symbol, and using extern
Inside of your project folder you should have a **.config/symbols** folder. Inside of it, there should a **symbols.txt**, and **function_symbols.txt** file. These files gets passed to the linker before linking. This is where you can manually define symbols, with their addresses, to be assessable as extern variables/functions in your C/C++/Zig code. This is what an example symbols.txt file could look like:
```
coins = 0x8080DD84;
lives = 0x8080DD86;
jump_height = 0x8080DD00;
player_position = 0x8080DC00;

ReturnCompletionPercentage = 0x800501C0;
DrawText = 0x80048250;
```

Once you have defined symbols in the text files, you can use extern them in your C/C++ code like so:
```c
typedef struct Vec3
{
    int x, y, z;
}Vec3;

//In Game Variables
extern short coins; 	 	
extern short lives; 	 	
extern int jump_height;	
extern int current_items[20];  
extern Vec3 player_position;   

//In Game Functions
extern int ReturnCompletionPercentage(void); 	 	
extern void DrawText(char* text_string, int x, int y);

```
Once you declare the symbols as **extern** variables/functions you can use them in your code like any other variable/function:
```c
//Mod Code
void CustomFunction(void) 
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
This is the manual way of adding symbols to be passed to the linker. **in_game** is just a shortcut for this process.

## Directly using a pointer in your code
If you want to avoid passing symbols to the linker to use as extern symbols in your codebase, you can create pointers that contain the memory addresses to the symbols you want to use, and dereference to get to the data.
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
        (*DrawText)("Mod Activated!", 10, 30);
    }
    return;
}
```
This approach has the downside of needing to dereference the symbols each time, and makes declaring function symbols trickier.

```
