# extern "C"
The ```extern "C"``` directive is used to ensure C ABI compatibility, and to ensure function names don't get mangled. It is required to be used a few places when doing code injection.  

For example, you must declare the function that gets jumped to/called from your hook function as **extern "C"** since the asm file references the function name
```c
extern "C" void CustomFunction(void) 
{
    //Custom Code
}
```
If you do not mark this function as extern "C", you will get a *undefined reference to `CustomFunction'* linker error.

# Using C++ to Interact With In Game Symbols
## Using the **in_game** shortcut
Similarly to in C, you can interact with in game variables and functions by simply declaring them with **in_game** before the type and name. You must then put the symbols in game memory address as a comment. However in C++ function symbols must be wrapped in an extern "C" block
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
extern "C"
{
    in_game int ReturnCompletionPercentage(void); 	 	//0x800501C0
    in_game void DrawText(char* text_string, int x, int y); //0x80048250
}
```
*Note that you MUST put the memory address of the symbol as a // comment next to the declaration. in_game is not a real keyword, just a shortcut i've added to avoid adding symbols manually*

Once you declare the symbols as **in_game** variables/functions with their memory address in a **//** comment, you can use them in your code like any other variable/function:
```c
//Mod Code
extern "C" void CustomFunction(void) 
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

Once you have defined symbols in the text files, you can use extern them in your C++ code like so:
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
extern "C" 
{
    extern int ReturnCompletionPercentage(void); 	 	
    extern void DrawText(char* text_string, int x, int y);
}
```
Once you declare the symbols as **extern** variables/functions you can use them in your code like any other variable/function:
```c
//Mod Code
extern "C" void CustomFunction(void) 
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
extern "C" void CustomFunction(void) 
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
This approach has the downside of needing to dereference the symbols each time, and makes declaring function symbols trickier.

# In Game Class Instances
When using in_game with class instances in C++, it's important to understand the distinction between the class's data members and its methods.

## Data Members
Declaring an instance of an in-game class with in_game allows you to directly access its data members as if they were part of your own code, like a C struct.  
## Class Methods
Methods (member functions) of in-game classes are part of the game's compiled code. They really are just regular functions, with a this pointer as the first argument.
## In Game Methods
You must define the methods you find in the game as regular in_game functions unassociated from the class. This is how it will usually show up in Ghidra anyways.  
You can then define your own wrapper method that calls the in_game function procedurally, passing in the this pointer. This approach allows you to interact with the methods of classes you have reverse engineered in an intuitive way  
Example:
```c
// Class Definition
class Player 
{
public:
    int x;
    int y;
    int z;
    int health;
    
    // Custom Wrapper Method
    void IncreaseHealth(int amount) 
    {
        IncreaseHealthMethod(this, amount);
    }
};

// In Game Variables
in_game Player main_player; //0x80050400

// In Game Functions
extern "C" 
{
    in_game void IncreaseHealthMethod(Player* me, int amount); // 0x800015100
}

// Usage
extern "C" void CustomFunction(void) 
{
    main_player.IncreaseHealth(10); // Call your class method to interact with in-game function (which is a method)
}
``` 
*Note: the first argument of the in_game function cannot be named **this** as **this** as its a keyword. Use something like **me** or **self***  

## Custom Class Methods
Since methods are just function calls with an implicit this pointer, that means we can create custom methods that weren't in the original game as well.
```cpp
// Class Definition
class Player 
{
public:
    int x;
    int y;
    int z;
    int health;
    
    // Custom Method
    void MoonJump(int speed) 
    {
        this->y += speed;
    }
};

// In Game Variables
in_game Player main_player; //0x80050400

// Usage
extern "C" void CustomFunction(void) 
{
    main_player.MoonJump(10); // Call custom class method on in_game instance of class
}
```