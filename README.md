# JDM - RTM

Desktop tool for GTA V 1.57 on PS4, for Windows and Mac.
Version 2.3.3, made by **jdm_drlft**.

There is a separate program for the native PS5 edition: JDM - RTM PS5. This one only works with the PS4 edition.

## Requirements

- A PS4 jailbroken with GoldHEN. The included ps4debug is for firmware 14.00, 14.02, 14.04 and 14.05.
- In GoldHEN > Server Settings: FTP and Payload Loader enabled.
- GTA V for PS4, version 1.57: CUSA00411 (Europe) or CUSA00419 (America).
- Windows 10 or 11 with .NET Framework 4.8, or macOS 12 or later (Apple Silicon or Intel).
- The computer and the console on the same network.

## Installation

Download the tool from the [Releases](../../releases) page. What changes in each version is in [CHANGELOG.md](CHANGELOG.md).

**Windows.** Extract the zip to a new folder of your own and open `JDM - RTM.exe`. Do not run it from inside the zip, and
do not extract it over version 2.0.0: some files have moved. To keep your backups, copy your `garage_backups` and
`rank_backups` folders to the new one.

**Mac.**

1. Drag `JDM - RTM` to Applications and open it.
2. The first time, macOS warns that it cannot verify the developer. Go to System Settings > Privacy & Security and
   click "Open Anyway". You only need to do this once.
3. Allow access to the local network. If you declined it: System Settings > Privacy & Security > Local Network.

## First use

1. Turn on GoldHEN, start GTA V and enter Online with your character.
2. Type the IP address of the PS4 and press `1. CONNECT PS4`. If ps4debug is not running, the tool sends its own copy to
   the Payload Loader.
3. Press `2. CONNECT GTAV` and wait for `Preflight: OK`. If the version is not 1.57, nothing is written.
4. Choose Character 1 or 2, make your change and switch sessions to see it.

`HOW_TO_USE` explains the tabs in detail.

## Features

| Tab | What it does |
| --- | --- |
| Main | The 20 outfits (name, components, import and export, show the ones the game hides), weapons and ammo, teleport, Fast run, Max stats, Max health, K/D, LS Car Meet, Arena War, CEO cash, Pegasus, Unlock all and properties |
| Names | Names of the organization, office, MC, clubhouse, yacht, nightclub, acid lab, pets and Arena War vehicles, with a preview |
| Vehicle | Colours, parts, wheels, tire design, liveries with pictures, neons, plate and saving to the garage |
| Garage Editor | The same for saved cars, blank or custom plates on all of them at once (BLANK ALL, NAME PRESET), Save all cars, Restore cars, garage import and export, the MOC trailer, and modded interiors for the Terrorbyte, Avenger and MOC |
| Tattoo Editor | Every tattoo, named in the language of your computer and in English, with presets in JSON files |
| Heist Editor | Cayo Perico, Diamond Casino, Doomsday, apartment heists, Kortz Center, other jobs, supplies and cooldowns |
| Stats Editor | Stats by group and more than 1,600 packed stats |
| Money-Rank | Money, rank and RP |
| Debug | Checks, captures to compare and your own lists of stats |

## Files

On Windows they are kept in the folder of the program. On Mac, in `~/Library/Application Support/JDM-RTM`
(Finder > Go > Go to Folder).

- `rtm.log`: a record of everything the tool does. Look here first if something fails.
- `garage_backups`, `rank_backups` and the `*_backup_*.txt` files: copies of the previous values.
- `livery_images`: livery pictures, downloaded from the GTA wiki when you open each car. To use your own, put it in the
  folder of the car with the number of the livery: `livery_images/calico/3.png`.
- `packed_extra.txt`: create it to add your own packed stats, with lines such as `pbool 110 1 | Clothes | Name`.
- `payload`: ps4debug-NG 1.3.5, with its license and where to get its source code.

## Status

Everything new in 2.1.0, 2.2.0 and 2.3 has been tested with a simulated PS4, not on a real console yet. The numbers of the packed stats
come from a list for PC, so try a few first. Keep your copy of 2.0.0 until you have checked this version.

## Safety and risks

- The game can crash. Make one change at a time.
- There is a risk of a ban in Online. Use an account you can afford to lose.
- Reading a value back right after writing it does not prove that the game keeps it. Change session and check again.

## Credits and license

(c) 2026 jdm_drlft. MIT License: see `LICENSE`.

The tool builds on the work of other people. The base, the addresses, the data, the payload and the third-party images
are listed in `CREDITS.txt`, together with their license notices.

Grand Theft Auto, Rockstar Games and PlayStation are trademarks of their respective owners. This program is not
affiliated with them.
