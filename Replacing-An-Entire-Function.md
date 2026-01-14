## TODO: THIS SHOULD BE UPDATED TO REFLECT THE REWRITE GUI

So we know how to hook into a function to call our own custom code, but how do we replace an entire function so that any time the game calls it, it calls our code instead and ***not*** the games code?

1. Find the address of any function you want to replace  
2. Make that address a hook in your mod, with it's own .s file
3. In the .s file you want to ```j/b``` jump/branch to a function in your own code.  
  
Anytime the game calls that original function, the first thing that will happens is we will jump to our own function, rendering the original code useless.

### An Example
Lets say I want to replace this CalculateCompletionPercentage function I found in Ghidra with my own function that always returns 100  
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/eb83bdfa-5866-4276-8b8d-a6897e39fb9d)  
  
First, I'll look at the assembly to determine the functions address, by looking at it's first instruction  
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/09b15a02-c242-4153-8d6f-2f35dce8003f)  
As we can see, the starting address of this function is ***8002bb20***.  
  
I'll make a hook in my mod called ***ReplaceCalcPercent*** and fill out it's info  
![ReplaceHook](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/c1d727b5-2973-439b-aaf3-d6ef1cde5ad3)

Then, I'll create a ***replace_calc_percent.s*** file in my asm folder, that looks like this
```py
# replace_calc_percent.s
j MyReplacementFunction
nop
```
This will replace the first instruction of the original function with an jump instruction to a function from our code called ***MyReplacementFunction***  
(*Note on MIPS there is a [Branch Delay Slot](https://en.wikipedia.org/wiki/Delay_slot#:~:text=The%20following%20example%20is%20MIPS%20I%20assembly%20code,%20showing%20both%20a%20load%20delay%20slot%20and%20a%20branch%20delay%20slot.), so **we have to put a nop** after the jump to ensure the next instruction in the original function doesn't run*)

Now, all we have to do is create a function called ***MyReplacementFunction*** in our codebase, and do whatever we want with it!
```c
// main.c
void MyReplacementFunction()
{
    return 100;
}
```