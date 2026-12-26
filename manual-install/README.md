# Install without the launcher

These are the same files the launcher installs, version **0.1.6**. Both players need the same version, it doesn't matter who used the launcher and who didn't.

## Install

1. Close the game.
2. Back up your saves: copy the folder `C:\Program Files (x86)\Steam\userdata\<your number>\578330` somewhere safe. The launcher does this for you, here you have to do it yourself.
3. Download these three files. Click a file, then the download button on the right:
   - [`XINPUT1_3.dll`](XINPUT1_3.dll)
   - [`lcump.dll`](lcump.dll)
   - [`lcump-manifest.json`](lcump-manifest.json)
4. In Steam, right-click LEGO City Undercover > Manage > Browse local files. This opens the game folder, the one with `LEGOLCUR_DX11.exe` in it.
5. Copy the three files into it. **If Windows asks whether to replace `XINPUT1_3.dll` and you never installed LCUMP before, stop:** it belongs to another mod, and the two can't be used together.
6. Start the game through Steam. The main menu now has "Online Multiplayer".

If the menu entry is missing, look into `%LOCALAPPDATA%\LCUMP\lcump.log`. The mod stays off if your version of the game is not the one it was made for.

## Update

There are no automatic updates this way. Close the game, download the three files again and replace the old ones. You can also switch to the launcher at any time, it recognizes the files.

## Uninstall

Delete `XINPUT1_3.dll`, `lcump.dll` and `lcump-manifest.json` from the game folder. Settings, logs and backups are in `%LOCALAPPDATA%\LCUMP`.

## What the files are

| File | What it does | SHA-256 |
|---|---|---|
| `XINPUT1_3.dll` | The game loads a file with this name for controllers. Ours loads the mod and passes the controller calls on to Windows. | `fe6a27956e6ac2961ffe7c94fc59a5fe15d206ffac921ad04f282d34896dd15a` |
| `lcump.dll` | The mod itself | `7729b918fac5afe9cd70b33cc083071d649524befd9e5c1c9f39cb35239e5e50` |
| `lcump-manifest.json` | Name, version and checksums, so the launcher knows these files are ours | |

To check a file, run this in PowerShell in the folder you downloaded it to:

```powershell
Get-FileHash .\lcump.dll
```

## What the launcher does

- Finds the game through Steam and checks that it's the supported version
- Copies your Steam saves to `%LOCALAPPDATA%\LCUMP\backups`
- Copies the two DLLs and the manifest into the game folder. No file of the game is changed
- Asks GitHub whether there is a new version
- Uninstall removes these three files again

The libraries inside LCUMP and their licenses are in [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt).
