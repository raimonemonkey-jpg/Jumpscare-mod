# 🎮 JumpscareMod for Gorilla Tag

A BepInEx mod that triggers a terrifying jumpscare when you load into Gorilla Tag. Perfect for pranking your friends!

## ⚠️ WARNING
**This mod will scare you!** It triggers automatically when the game loads with:
- 🔴 Full-screen red flash
- 👻 "GET OUT!" text
- 🔊 Loud synthetic scream sound

**Only install if you're mentally prepared!**

---

## 📥 Installation

### Prerequisites
- **Gorilla Tag** (Steam)
- **BepInEx 5.4.x** installed in Gorilla Tag directory
  - Location: `C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\BepInEx\`
  - If not installed, see [BepInEx Setup Guide](#bepinex-setup)

### Steps
1. Download the latest `JumpscareMod.dll`
2. Place it in:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\BepInEx\plugins\
   ```
3. Launch Gorilla Tag
4. **Get jumpscared! 👻**

---

## 🚀 How It Works

**Timeline:**
- **Game Load** → Mod initializes
- **+0.5s** → Black screen appears
- **+0.5s** → Screen flashes **BRIGHT RED**
- **+0.5s** → "GET OUT!" text appears
- **+0.5s** → Scream sound plays at full volume
- **+2.0s** → Screen and text fade to black
- **+2.0s** → Jumpscare complete (one-time only)

**One-Time Trigger:** The jumpscare only plays once per game session. Reload the game to see it again.

---

## 🛠️ Customization

You can modify the mod by editing `JumpscarePlugin.cs` before building:

### Change the message
```csharp
text.text = "GET OUT!";  // Change this line
```

### Change the flash color
```csharp
blackImage.color = new Color(1f, 0f, 0f, 1f);  // R, G, B, A
// Examples:
// Red:   new Color(1f, 0f, 0f, 1f)
// Blue:  new Color(0f, 0f, 1f, 1f)
// Green: new Color(0f, 1f, 0f, 1f)
// White: new Color(1f, 1f, 1f, 1f)
```

### Change timing
```csharp
yield return new WaitForSeconds(0.5f);  // Wait before flash
yield return new WaitForSeconds(1.5f);  // How long to show jumpscare
```

### Change text size
```csharp
text.fontSize = 100;  // Make bigger or smaller
```

### Change sound volume
```csharp
audioSource.volume = 1f;  // 0.0 (silent) to 1.0 (max)
```

---

## 🔨 Building from Source

### Prerequisites
- **.NET 6.0 SDK** installed
- **Visual Studio Code** or any text editor
- Gorilla Tag installed with BepInEx

### Steps
1. Open terminal in the mod directory
2. Run:
   ```powershell
   dotnet build -c Release
   ```
3. The DLL will be generated at:
   ```
   bin/Release/net6.0/JumpscareMod.dll
   ```
4. Copy to BepInEx plugins folder:
   ```powershell
   Copy-Item "bin/Release/net6.0/JumpscareMod.dll" "C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\BepInEx\plugins\"
   ```

---

## 📋 Project Structure

```
JumpscareMod/
├── JumpscarePlugin.cs      # Main mod code
├── JumpscareMod.csproj     # Project configuration
├── bin/
│   └── Release/
│       └── net6.0/
│           └── JumpscareMod.dll  (compiled output)
└── README.md
```

---

## 🔧 BepInEx Setup

If you don't have BepInEx installed:

1. Download **BepInEx 5.4.x** (x64 for Gorilla Tag)
   - https://github.com/BepInEx/BepInEx/releases
2. Extract to Gorilla Tag folder:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\
   ```
3. Launch Gorilla Tag once (BepInEx will auto-configure)
4. You should see a `BepInEx` folder created with `plugins/` subfolder

---

## 🎯 Compatibility

- **Gorilla Tag Version:** Any version with BepInEx
- **OS:** Windows only
- **.NET:** Requires .NET 6.0+ on host system (not needed in-game)
- **Other Mods:** Works with other mods (no conflicts)

---

## 🐛 Troubleshooting

### "Mod doesn't load"
- Check BepInEx is installed at: `C:\Program Files (x86)\Steam\steamapps\common\Gorilla Tag\BepInEx\`
- Verify DLL is in: `BepInEx\plugins\JumpscareMod.dll`
- Check BepInEx logs: `BepInEx\LogOutput.log`

### "No jumpscare happens"
- Make sure you're starting a NEW game session (not reloading in-game)
- Check if mod loaded in BepInEx logs (should see "Jumpscare mod loading...")
- Verify volume is turned up

### "Build fails"
- Make sure .NET 6.0 SDK is installed: `dotnet --version`
- Verify Gorilla Tag is installed at default Steam path
- Check assembly paths in `.csproj` file

---

## 📝 Source Code

All source code is included and fully commented. Feel free to modify!

**Main Components:**
- `JumpscarePlugin.cs` - Main BepInEx plugin class
  - `TriggerJumpscare()` - Creates and displays jumpscare effect
  - `CreateScreamAudio()` - Generates synthetic scream sound

---

## ⚖️ License

Free to use, modify, and distribute!

---

## 💬 Notes

- This mod is meant for **trolling your friends** 😄
- The jumpscare effect is **one-time per session**
- All changes are **non-destructive** (just UI effects)
- **No game data** is modified or saved

**Have fun scaring your friends in Gorilla Tag! 👻**

---

## 📞 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review BepInEx logs in `BepInEx/LogOutput.log`
3. Verify all paths and file locations match this guide
