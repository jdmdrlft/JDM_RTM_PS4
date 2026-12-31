# JDM - RTM changelog

The most recent version comes first.

## 2.3.4 - December 31, 2026

### Fixed
- Fixed a problem with money.

## 2.3.3 - December 31, 2026

### Fixed
- **Imported outfits were in the tool but not in the game.** Each time you change clothes, and when it starts, the game hides
  the outfits that wear something your character does not own, so often only one was left. Now importing an outfit, or saving
  its components, also makes those clothes yours. Clothes that Rockstar keeps locked (events, or never released) cannot be
  kept that way: the log says which ones, and they stay until you close the game. Still to be confirmed on a real console.

### Added
- Main > **SHOW ALL IN GAME** (over the list of outfits): shows again the outfits that the game hid. They have the mark
  `hidden in game` in the list.

## 2.3.2 - December 31, 2026

### Fixed
- BLANK ALL, NAME ALL and saving a car stopped with "STAT_GET_LICENSE_PLATE ... does not start like a native handler". The
  address of that function was wrong for PS4: now the tool finds it by its code. If it is not there, the plates are written
  anyway, only without reading them back.
- New cars do not use the save slot 0 while there is another one free: it is the only one that the game places again when it starts.

### Added
- Refresh garages says when a car is in another garage or space than the last time (`MOVED`).

## 2.3.1 - December 31, 2026

### Fixed
- **What was written in the garage went back to how it was after closing the game.** The tool asked the game to save in a
  different way from the game itself. Now it asks exactly like the game does. This affects everything saved in the character
  (cars, plates, colours, unlocks and stats), not only the cars. On a real PS4 a car already stayed with 2.3.0, so this is mainly for the PS5 version.
- If the console says that it could not save, the log says so instead of "accepted".
- The mark that builds a car again in the garage is no longer saved with the car.

### Added
- Garage Editor > **RESTORE CARS**: the tool keeps a copy of your cars on the PC (`garage_backups/cars_MP0.txt`). If any of them
  comes back without its paint or parts, or as it was before your changes, Refresh garages says which one and what changed,
  and this button puts it back.
- Refresh garages says if every car is saved with its paint and parts, or which ones are not.
- BLANK ALL and NAME ALL also save whole the cars that an older version left half saved.

## 2.3.0 - December 31, 2026

### Added
- Garage Editor > **BLANK ALL**: an empty (ghost) plate on every vehicle you have saved, in all your garages.
- Garage Editor > **NAME PRESET**: type up to 8 letters, numbers or spaces (for example JDM) and press **NAME ALL** to put
  that plate on every vehicle. **Undo plates** puts back the ones you had.
- Garage Editor > **Save all cars**: saves every vehicle again with its parts. Use it once for cars added with an older version.
- **Max health** (under Max stats): the five health upgrades of ranks 20 to 100.
- Tattoo Editor: Import and Export of presets in JSON files. Tattoos are found by part of the body and name, so presets of
  other tools with names work too. Import only ticks them: press Save to character to write them.
- Give all weapons: 14 more weapons, such as the Stun Rod, the Battle Rifle or the Tactical SMG, and the parachute.

### Changed
- Max health, Unlock all and Give all weapons are highlighted.
- Give all weapons also saves the weapons as yours, so the game gives them back in the next session. It now says how many
  your character really has.
- Export all leaves out the empty outfit slots.

### Fixed
- **Cars lost after closing the game.** The game builds the garage again from the stats every time it starts, and the tool
  only left the model there. Now it writes the whole car (parts, paint, plate, insurance), as the game does, after adding,
  replacing, editing or undoing. Each new car also goes to the slot of its own space.
- Cars could go to the three bicycle spaces of a garage, where the game saves no parts and no plate. Now only bicycles go there.
- The Garage Editor only read the first 270 saved vehicles. Now it reads all the ones this version of the game has.
- **Outfits imported into empty slots did not show up in the game.** The slot was not marked as saved. It also asks the game
  to save after importing.
- Empty outfit slots can be selected, so you can import without replacing the outfits you have. An outfit without a name gets one.
- Import multiple: a file with several outfits without names was read as only one. Names at the end of each outfit and titles
  on their own line work too.
- Set rank and the garage options say which character you have to choose when the wrong one is selected.
- "Vehicle change incomplete" came up only because the car was not your personal vehicle.
- When the PS4 stopped answering, the tool kept using the broken connection and everything after it could fail. Now it
  disconnects and tells you to connect again.
- Tattoo Editor: the column of names was repeated when the computer is in English.

## 2.2.0 - December 31, 2026

### Added
- **Unlock all**: 197 more stats. Holiday liveries, chameleon wheel paints and plates, login shirts, hipster shirts, rank
  clothes, weapon kits and parts, car parts and clothes given by Rockstar.
- **Heist Editor > Supplies > Reset cooldowns**: puts to 0 the waiting times of heists, businesses, missions, robberies and
  peyotes that are running. The old values are saved first in a `cooldown_backup` file.

### Changed
- The window can be resized for real. The lists, the garages, the vehicle options, the tattoos and the log use the extra
  room when it grows.

### Fixed
- When the window was made small, its content could jump to one side or disappear.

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
