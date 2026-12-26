# JDM - RTM 2.0.0

JDM - RTM is a desktop editor for **GTA V 1.57 on PS4**. Browse garages, customize vehicles, edit names, and compare character stats from Windows or macOS.

Developed by **jdm_drlft**, based on [Arise - RTM](https://github.com/Amethxst/Arise-RTM-GTAV-PS4) by **yAmethxst**. See the [2.0.0 changelog](CHANGELOG.md).

## Installation

Download the package for your operating system from **Releases**. Your computer and PS4 must be on the same network. The console needs GoldHEN and ps4debug.

### Windows

1. Make sure .NET Framework 4.8.1 is installed.
2. Extract the entire ZIP to a folder you can write to.
3. Run `JDM - RTM.exe`. Keep `jdm_backend.dll`, `profile.ini`, `offsets.ini`, and the resource folders alongside the executable.

To update an existing installation, close the app and back up its folder. If you have an update ZIP, extract it into that folder. Replace the executable and DLL together.

### macOS

1. Set up Wine with a compatible .NET Framework 4.8.1 environment. The DMG does not include Wine.
2. Open the DMG and copy `JDM RTM.app` to **Applications**.
3. Launch the app from **Applications**. It stores working files in `~/Library/Application Support/JDM-RTM/Neon`.

The macOS package uses a compatibility launcher. If Wine is unavailable, the launcher can also try Mono with WinForms and XQuartz. This fallback is experimental, and some image features may be unavailable. The app is unsigned and has not been notarized, so macOS may block it.

## Connect and check your garage

1. Enter your console’s IP address. Select **Connect PS4**, then **Connect GTAV**.
2. Select your active character. **MP0** is the first character and **MP1** is the second.
3. Open **Garage Editor → Refresh garages**. Check the vehicle model, plate, and slot before applying changes.

The five **Wanted Stars** in the header light up as you click, type, or scroll. They fade one at a time after a pause. They do not affect your wanted level in the game.

## Mobile Operations Center license plate

**Garage Editor → Bunker** lists four bays.

| Bay | Contents |
| --- | --- |
| 01 · MOC Garage | Personal vehicle stored inside the MOC |
| 02 · Anti-Aircraft Trailer | Anti-aircraft trailer |
| 03 · MOC Cab | Hauler Custom or Phantom Custom |
| 04 · MOC Trailer | Mobile Operations Center trailer |

The trailer has its own **plate style**. The game automatically copies the cab’s plate text to the trailer when it attaches them. The trailer editor has no separate text field.

1. Select **04 · MOC Trailer → Edit trailer** and choose a **Plate style**.
2. If you want the editor to request a save, enable **Save after write** before applying the change.
3. Select **Apply trailer**, review the summary, and confirm.
4. Return the MOC to storage, request it again, and check the plate.

## Other features

- **Garage Editor** exports vehicles and imports JSON into the selected slot. Importing replaces the existing vehicle. If the file contains multiple vehicles, you can choose one.
- **Vehicle** lets you change paint, wheels, horns, plates, and other options supported by the model.
- **Names** supports Arena War vehicles and fields of up to 62 bytes. Some characters take more than one byte.
- **Debug** lets you save two snapshots of the same character’s stats and compare them.
- The app also includes outfit, tattoo, heist, and stats editors.

## Compatibility and backups

A vehicle may appear in the catalog even if your game version does not support it. If a slot is unverified, check the active character and refresh the garage list before continuing.

Keep the backups in `garage_backups`. Check your changes again after restarting the session. An immediate read-back cannot confirm that the game will retain them.

This build has passed simulated tests. Testing on PS4 and visual checks on Windows and macOS are still pending. When reporting an issue, include the app version, operating system, tab, and steps to reproduce it. Remove IP addresses and personal details from screenshots.

## Credits and licenses

The full package includes `CREDITS.txt`, `LICENSE`, `LICENSE-NamesRTM`, and the ps4debug-NG license and source code notices. Keep these files when redistributing the package.

JDM - RTM is an independent project with no affiliation with Rockstar Games.
