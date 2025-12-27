The Assembly Viewer lets you view the disassembled machine code of your compiled mod.  
  
This can come in handy for a few reasons:
- A. You want to see how the compiler optimized certain functions
- B. You want to see where the compiler placed certain functions in your codecave
- C. You want to see how many instructions certain functions take up.

## How to use
To open the Assembly Viewer, click **Tools->Assembly Viewer**  
  
On the left, you will see a list of all the functions from your source code, disassembled.
    
At the top you can sort alphabetically, or by instruction count to see the largest functions first.  
You can also search for function names at the top.  
  
Once you click on a function, the top of the assembly will show you: 
- Which section it lives in  
- The amount of instructions it takes up  
- The amount of bytes it takes up  
  
Then in the main view, you'll see: 
- The function's location in memory as blue text  
- The machine code as hex in yellow text  
- The disassembled machine code