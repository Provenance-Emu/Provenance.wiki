<!--- Reference Links --------->
[memcardrex]: https://github.com/ShendoXT/memcardrex
<!------------------------------>

```
ROUGHT DRAFT
```

There are two ways to save your progress in Provenance: the native in-game save, known as *Battery Saves*, and freezing the state of the emulator anywhere in a game called *Save States*.

- **[Battery Saves](#battery-saves)**
  - [Saving Games](#saving-games)
  - [Supported Formats](#supported-formats)
  - [Converting Formats](#converting-formats)
  - [Importing Saves](#importing-saves)
- **[Save States](#save-sates)**
  - [Saving States](#saving-states)
  - Importing States

# Battery Saves
A Battery Save is the term used to describe a save file that is created by a game (as opposed to a Save State which is created by the emulator). The format of a battery save is determined by the developers of the game when it was originally programmed, so it does not change if an emulator core is updated or changed.

## Saving Games
A battery save file is created by the game when you use the game's built-in save functionality. For example, if you are playing Pokemon for Gameboy, and you choose to save the game from the game's main menu, it will create a save file in `Battery Saves/[ROM-Filename]/[ROM-Filename].sav`.

## Supported Formats
| Manufacturer | System                                             |  Supported Format(s) / Extensions     |
|--------------|----------------------------------------------------|---------------------------------------|
| Sony         | Playsation                                         | `.mcr` |

*(more details coming…)*

## Converting Formats
### PSX/PS1
If you have memory card files from another emulator you can convert them to `.mcr` via:
- Windows: [MemcardRex][memcardrex]

## Importing Saves
Since these files are created and managed by the game, you are able to move them between emulator implementations and they should still work as intended, unlike save states which are emulator dependent, unless they are of a different format, and will require [conversion](#converting-saves).

<sub>It makes things easier if you run the game at least once within Provenance so that it can create the required directories and filename structures.</sub><br>

1. Start the web server in Provenance.
2. Navigate to `Battery States/[ROM-Filename]/`
3. Upload your save file into this folder.
4. Make sure the save's filename is `[ROM-Filename].sav` (rename it to match if it is not).
5. Stop the web server.
6. Load the ROM.
7. Use the game's native in-game loading to load the game.

<sub>&nbsp;⚠️ If the game does not show the save, make sure the file name is correct as described above. If it still does not show, then it's possible that the save was created with a different region, or version of a ROM that uses a different save format and will only be compatible with the ROM version/region it was created with.</sub><br>

# Save States
*(details coming…)*

## Saving States
*(details coming…)*