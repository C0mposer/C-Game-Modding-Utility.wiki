Depending on the platform your game is on, you will need to use different emulators/debuggers/tools in order to find a hook manually. So this tutorial will assume some knowledge on the reverse engineering tools available for your games console, as well as some assembly language.

## Finding an every-frame hook

### Replacing the return from a function call
Depending on the game platform's assembly language, a return from a function could look a few different ways:  
- PS1/PS2/N64 (MIPS):
```jr ra```  
- Gamecube/Wii (PPC):
```br```  
What these instructions essentially do, is jump to the "return" register, which is stored when a function is called with a link. So it takes the program back to whatever called the function.  
If we replace the return at the end of an ideal hook function with a jump/branch to our custom code we, instead of jumping back to the return register, jump to our custom code! What's nice about this approach, is that we aren't changing any important instructions. And since we aren't updating the return register, once our custom code returns at the very end, it will automatically jump back to where it needs to! (*note, this is why we don't use a jal/bl when replacing a return. We DON'T want to update the return register, since that is what makes this trick work*)
This is a very basic visualization of the concept:
![image](https://github.com/C0mposer/C-Game-Modding-Utility/assets/78276528/2eae007a-e94a-4d92-ae48-c30de2254e5d)



TODO