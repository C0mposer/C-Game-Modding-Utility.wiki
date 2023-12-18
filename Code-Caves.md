# What is a Code Cave?
A code cave is a series of unused bytes in the game's executable, that get loaded into memory. Code caves inside a game's memory are often used as areas for injecting custom instructions.  

You will need to find at least 1 code cave in the game you intend on modding, so that there is a place for your custom code to exist.  
This tool will compile your C/C++/Zig files, and inject the outputted binary files into the code cave sections you specify    

Here is a visualization of the concept:  

https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/8f3722f9-5782-46b6-8ee5-b077ee9e961d

In this example, I have compiled a moon jump mod, and it is being injected over some debug text at the address 0x803B99C0



# Finding A Codecave

## Looking in the Executable

### Debug strings

### A list of 0's

## Ensuring it exists in RAM Also