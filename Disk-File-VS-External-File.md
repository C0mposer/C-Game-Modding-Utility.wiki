In the "Game Files to Inject Into" Tab, you might notice that there are two types of files allowed:

**Disk Files (DF):** Files from inside the game folder
- When you choose a file from **inside** of the game folder, it will automatically mark it as a disk file (DF)
- Disk files automatically patched and included in ISO rebuild
- This is the standard workflow

**External Files (EF):** Files from outside the game folder
- When you choose a file from **outside** of the game folder, it will automatically mark it as an external file (EF)
- File gets patched, but NOT automatically included in ISO
- Patched file gets placed in build/ folder next to patched ISO
- You handle final placement manually

## When to Use External Files
1. **File is encrypted**
   - Decrypt it first
   - Choose decrypted file as external
   - Inject your code/patches
   - Re-encrypt the patched file manually
   - Manually rebuild with re-encrypted file

2. **File needs other special handling/post-processing**
   - Custom compression/decompression
   - File that need post-processing
   - Etc

## Example: Encrypted File
Let's say, some game has a `PLAYER.DAT` file that is encrypted, that you want to patch.

**Workflow:**  
1. **Decrypt:** Use whatever decryption tool is needed
   ```
   decrypt.exe PLAYER.DAT PLAYER_decrypted.DAT
   ```

2. **Add decrypted file as game file:** Choose `PLAYER_decrypted.DAT` from outside the extracted game folder
   - Shows as **EF** in file list

3. **Modifications:** Add your code/patches to `PLAYER_decrypted.DAT` in the Modifications tab

4. **Build ISO:** Rebuild's the game ISO, and creates `build/patched_PLAYER_decrypted.DAT` as a separate file

5. **Re-encrypt:** Use whatever encryption tool is needed
   ```
   encrypt.exe build/patched_PLAYER_decrypted.DAT PLAYER.DAT
   ```

6. **Manually Rebuild:** Manually rebuild the game ISO with the re-encrypted, modified `PLAYER.DAT`

---
  
  
I do plan on eventually implementing a feature where you can run arbitrary scripts on patched external files before the ISO rebuild, so that the tool can still handle the rebuild, but chances are if you're working with more complex encrypted files, you have the know-how to rebuild again manually.
