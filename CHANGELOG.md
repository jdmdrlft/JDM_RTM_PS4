# JDM - RTM changelog

The most recent version comes first.

## 2.1.0 - December 30, 2026

### Added
- **Main > Max stats**: stamina, strength, lung capacity, driving, flying, shooting and stealth at 100.
- **Main**: Import multiple accepts files with several outfits, and Export all outfits saves the 20 at once.
- **Vehicle and Garage Editor > Tire design**: depends on the type of wheel.
- **Vehicle and Garage Editor > Livery**: picture and name of every livery.
- **Garage Editor > Modded interior**: the Terrorbyte now has the colour and the wall design separately, with 25 modded
  interiors.
- **Tattoo Editor**: two columns of names, one in the language of your computer (Spanish, French, German, Italian or
  Portuguese) and one in English.
- **Heist Editor > Other jobs**: Cluckin' Bell with its equipment, Salvage Yard, Auto Shop, Agency, Garment Factory,
  Oscar Guzman with its extras and KnoWay Out.
- **Heist Editor > Supplies**: snacks and armour, popularity and cargo of the businesses, bad sport and the LS Car Meet
  prize ride.
- **Heist Editor > Kortz Center**: paintings for the mansion, awards of the heist and the Raiju livery.
- **Stats Editor**: Business, Inventory and Heists groups.
- **Stats Editor > Packed stats**: more than 1,600 values by name (clothes, collectibles, research, weapons, mansion
  decoration, Gun Van and others), with a backup before each write and an undo.
- **Mac version**, without emulators.
- Visual Studio solution, a simulated PS4 and engine tests in the source code.

### Changed
- Unlock all also turns on the unlocks of the packed stats list.
- New client of its own to talk to ps4debug. It replaces the external library used before.
- Code reorganized into `JDM.RTM`, `JDM.RTM.Names` and `JDM.RTM.Network`.
- The payload and its license are now in the `payload` folder.
- All the credits and license notices are now in `CREDITS.txt`.
- README, changelog and data files are now in English.

### Fixed
- If the console closed the connection in the middle of a read, the tool could wait forever. It now shows the error.
- Unlock all could go one value at a time without saying so when the game handed out memory it could not use. It now asks
  for another block and, if it still has to go slowly, the log says how much is left.
- Garage Editor skipped the window tint of some vehicles, such as the Avenger.

### Not included
- Career Progress, which the PS5 tool has: the PS4 edition of the game does not have it.

## 2.0.0 - December 26, 2026

### Mobile Operations Center
- The bunker shows the personal garage, the anti-aircraft trailer, the cab and the trailer of the MOC separately.
- Edit trailer lets you choose the plate style of the trailer, default options included. The text is shared with the cab,
  and changing it needs its own checkbox.
- The editor checks the plate before applying it and accepts up to eight letters, numbers or spaces. The previous text is
  kept in the backup.
- Colours, pearlescent, decoration and installed turrets can be edited.
- Fixed the personal vehicle assigned to space 01 and the check of the trailer when connecting.

### Vehicles and garages
- Import JSON, next to Edit car, replaces only the selected car and lets you choose one from a file with several.
- Reviewed how RGB colours are saved and how changes in saved cars are checked.
- More vehicles, pictures and mod options. Added the names of the Halloween horns and other variants.
- The log lists saved cars that could not be matched to a garage.

### Names and stats
- Names includes Arena War vehicles and fields of up to 62 bytes.
- Debug can compare captures of stats, trailer settings included.
- Updated the list of Main > Unlock all.

### Known limitations
- The bunker copies the plate text of the cab again when the trailer is attached. Only the style is independent.
- Which vehicles and mods work depends on the version of the game.
