# Automatically Finding a Hook
If you are modding a PS1, PS2, Gamecube, or Wii game you should be able to find an every-frame hook automatically. Simply click the **Try to automatically find hook** button at the top left of the utility, and you are done!
![hook](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/46c038c1-7d63-4112-9cc5-e5a5729c0b3e)

# Manually Finding a Hook
Depending on the platform your game is on, you will need to use different emulators/debuggers/tools in order to find a hook manually. This tutorial will assume some knowledge on the reverse engineering tools available for your games console, as well as some assembly language.

## Finding an every-frame hook
### PS1
TODO
### PS2
TODO
### Gamecube/Wii
TODO
### N64
TODO

## Redirecting hook function to custom code
There are a few different methods we can use to redirect the hook function to our custom code

### 1. Replacing the return
Depending on the game platform's assembly language, a return from a function could look a few different ways:  
- PS1/PS2/N64 (MIPS):
```jr ra```  
- Gamecube/Wii (PPC):
```br```  
What these instructions essentially do, is jump to the "return" register, which is stored when a function is called with a link. So it takes the program back to whatever called the function.    
If we replace the return at the end of an ideal hook function with a jump/branch to our custom code we, instead of jumping back to the return register, we jump to our custom code! What's nice about this approach, is that we aren't changing any important instructions. And since we aren't updating the return register, once our custom code returns at the very end, it will automatically jump back to where the original function would have!  
(*note, this is why we DO use a j/b, and don't use a jal/bl when replacing specifically a return. We DON'T want to update the return register, since that is what makes this trick work*)  
This is a very basic visualization of the concept:
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/71283808-2919-438e-98dc-06b70205b9ab)

Lets take a look at what is happening with the decompiled output of a hook function in Ghidra.  
Here is the VIWaitForRetrace function in a normal version of a Gamecube game, compared to a modded version that uses it as a hook:
![image](https://github.com/C0mposer/C-Game-Modding-Utility/blob/main/images/b%20replace%20ghidra.png?raw=true)
As you can see in the modified version, there is an extra function call at the bottom, to **FUN_803d9140**. This is the custom function being branched to in my code cave. So, it is just like if the VIWaitForRetrace function was calling my custom function every time before returning. It's like magic!

### 2. Replacing a function call
Depending on the game platform's assembly language, a function call could look a few different ways:  
- PS1/PS2/N64 (MIPS):
```jal```  
- Gamecube/Wii (PPC):
```bl```  
What these instructions do is jump to a specified function, and then store the return register for returning later.  
If we replace a function call inside of an ideal hook function with a jal/bl to our custom code, we instead of jumping to the the original function, jump to our custom code. We have an issue though, that original function call is no longer happening. What we can do however, is call that original function as the first thing in our custom code. So if the jal/bl we are replacing is to ```foo()```, just call **foo()** as the first thing in your custom code. This approach can work well, but has a bit more set up. (*note, we DO use a jal/bl, not a j/b when replacing a function call. We DO want to update the return register, since we do want to return back to whatever called the replaced function, since it has yet to return.*)
This is a very basic visualization of the concept:
![call_image](https://github.com/C0mposer/C-Game-Modding-Utility/blob/main/images/call%20hook.png?raw=true)