This tool allows you to inject your mod directly into a supported emulator's RAM, for rapid testing.

## Supported Emulators

### PlayStation 1
- **PCSX-Redux**  (recommended)
- **DuckStation** (recommended)
- **BizHawk**  
- **Mednafen** (*version 1.29, 1.31 only*)

### PlayStation 2
- **PCSX2**

### GameCube/Wii
- **Dolphin**

## Emulator Specific Setup
Before injecting, there are some settings you must turn on in each emulator.

### Dolphin
**Each time** you inject your code, you must refresh the JIT Cache by clicking JIT->Refresh Cache.   
(You must do this every time!)   

### PCSX2
#### Modern PCSX2:
You must enable PINE before injecting into modern versions of PCSX2  
- A. Show advanced settings by clicking: **Tools->Show Advanced Settings**  
- B. Navigate to advanced settings by clicking: **Settings->Emulation**, the click on the **Advanced** tab on the left.  
- C. Enable PINE by scrolling down, and click the **Enable** checkbox underneath **PINE Settings**
- D. Make sure **Slot** is set to **28011**

#### PCSX2 V1.6.0:
With this version of PCSX2, you can only inject when in interpreter mode.
- A. Click **Config->Emulation Settings**
- B. Under **EmotionEngine**, click **Interpreter**.  
(Emulation will lag when in interpreter mode. For this reason, I highly recommend using modern versions of PCSX2 for injection.)  

### PCSX-Redux
You must change a few settings in PCSX-Redux to allow injection:
- A. Go to **Configuration->Emulation**
- B. **Dynarec CPU** should be **Unchecked**
- C. **Enable Debugger** should be **Checked**
- D. **Enable Webserver** should be **Checked**
- E. The Web server port should be **8080**  

### DuckStation
You must be on **Interpreter** to inject code into Duckstation  
- A. Go to **Settings->Console**  
- B. Under **CPU Emulation** change **Execution Mode** to **Interpreter (Slowest)**  

### BizHawk
Currently, you can only inject into BizHawk when using the Octoshock core. Nymashock is currently not supported.  
  
Make sure you have it selected here: Config->Preferred Cores->PSX->Octoshock

### Mednafen
Currently, you can only inject into Mednafen versions 1.29 & 1.31. It should work out of the box.

## How to Inject

**GUI:**
1. Compile your mod first
2. In Build tab, under Emulator Inject first hit "Refresh" to find the emulators open on your PC
3. Choose the emulator you'd like to inject into
4. Click **Inject into Emulator**

**CLI:**
```bash
mod_utility.exe inject MyProject <emulator_name>

mod_utility.exe inject MyProject dolphin
```

