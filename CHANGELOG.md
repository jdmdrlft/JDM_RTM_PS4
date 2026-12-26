# Changelog

## 2.0.0 — December 26, 2026

### Desktop interface

- Added a neon purple macOS edition with a compatibility launcher. The Windows edition retains the original green palette.
- Updated the header with vector lettering and redesigned the tabs, buttons, and selection controls.
- Added five animated Wanted Stars that respond to clicks, keyboard input, and scrolling. They fade one at a time after a pause.
- Added scrolling for displays where the full window does not fit.

### Mobile Operations Center

- Separated the personal garage, anti-aircraft trailer, MOC cab, and MOC trailer into four bunker bays.
- Added a **Plate style** selector to **Edit trailer**, including the default option.
- Removed the shared plate text field after a reported crash. The game automatically copies the cab’s plate text to the trailer when they are attached.
- Added controls for paint colors, pearlescent finish, wheel color, livery, and installed turrets.
- Fixed personal vehicle assignment to bay 01 and updated how the editor validates trailer data on the first read after connecting.

### Vehicles and garages

- Added **Import JSON** next to **Edit car**. It replaces only the selected vehicle and lets you choose one entry from a file containing multiple vehicles.
- Updated RGB color saving and the checks that verify changes to stored vehicles.
- Expanded the vehicle catalog, image collection, and modification options. Added names for Halloween horns and other horn variants.
- Updated the log to identify stored vehicles that the editor could not match to a garage.

### Names and stats

- Added Arena War vehicles and support for fields of up to 62 bytes in **Names**.
- Added stat snapshot comparisons in **Debug** and included MOC trailer settings.
- Updated the list of stats used by **Main → Unlock All**.

### Known limitations

- The trailer’s plate style can be set independently. Its text follows the cab’s plate.
- Vehicle and modification support depends on the game version. Save persistence on PS4 still needs verification.
- The macOS launcher requires a separate compatibility environment. The app is unsigned and has not been notarized. Visual checks on Windows and macOS are pending.
