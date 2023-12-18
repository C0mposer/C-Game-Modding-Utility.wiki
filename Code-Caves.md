# What is a Code Cave?
A code cave is a series of unused bytes in the game's executable, that get loaded into memory. Code caves inside a game's memory are often used as by modders for injecting custom instructions. Code caves can be debug strings, a series of 0's, etc.  

You will need to find at least 1 code cave in the game you intend on modding, so that there is a place for your custom code to exist.  
This tool will compile your C/C++/Zig files, and inject the outputted binary files into the code cave sections you specify    

Here is a visualization of the concept:  

https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/7c39b628-9620-4406-9f62-054f3823e82a

In this example, I have compiled a moon jump mod, and it is being injected over some debug text at the address 0x803B99C0



# Finding A Code Cave in the Executable
Finding a code cave can be a real *needle in a haystack* searching experience. Often times, it's scrolling through the games executable in a hex editor until you find an area that looks promising. There are a few things you should be looking out for

### Debug strings
Debug strings are strings that were left behind by some functions that can throw errors, or functions that try to print things to the console. When scrolling through the games executable in a hex editor, look for common strings that indicate some kind of error/debug message. "Error", "Cannot find __" "Unable to locate ___" etc.

For example, here is some debug text I can use as a codecave starting at 0x3b99c0 in this games executable
![hex editor2](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/03ac0cc5-8ece-4522-87d1-b37ae54ddfd3)


### A list of 0's
***Sometimes*** there can be a list of 0's used for padding in the games executable that still gets loaded into memory. If so, this could be used as a code cave. Be careful, as sometimes the game will use these padding bytes in memory too. These can be harder to find in memory, unless you can search for the bytes before the 0's begin.

Here is an example:
![Hex 0s](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/dfb24ed3-631f-4aed-a95a-21c4163b722b)

# Ensuring the Code Cave Loads into RAM
Once you have found a code cave in your games executable **you must ensure the area also gets loaded into RAM**. You can use the [memory searching tools](https://github.com/C0mposer/C-Game-Modding-Utility?tab=readme-ov-file#recommended-tools) to search for the bytes in the code cave, to find where it may exist in the games memory.

![compare codecave](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/e5a8f45a-813e-4845-867d-94a41ed59dbf)
As you can see, in this example the code cave is at  
- **0x432730** - in the executable   
- **0x80436630** - in the games memory  
