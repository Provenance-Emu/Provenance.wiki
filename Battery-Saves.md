# What is a Battery Save?
A Battery Save is the term used to describe a save file that is created by a game (as opposed to a Save State which is created by the emulator). The format of a battery save is determined by the developers of the game when it was originally programmed, so it does not change if an emulator core is updated or changed.

# Creating Battery Saves
A battery save file is created by the game when you use the game's built-in save functionality. For example, if you are playing Pokemon for Gameboy, and you choose to save the game from the game's main menu, it will create a save file in `Battery Saves/[ROM-Filename]/[ROM-Filename].sav`.

# Importing Battery Saves
Since these files are created and managed by the game, you are able to move them between emulator implementations and they should still work as intended, unlike save states which are emulator dependent.

It makes things easier if you run the game at least once within Provenance so that it can create the required directories. This saves you doing extra work, and removes any chance of a typo when naming directories.

To import a save:

- Start the webserver in Provenance
- Navigate to `Battery States/[ROM-Filename]/`
- Upload your save file into this folder
- Make sure the save's filename is `[ROM-Filename].sav` (rename it to match if it is not).
- Stop the webserver
- Load the ROM
- Use the game's built-in loading functionality to load the game

⚠️ If the game does not show the save, make sure the file name is correct as described above. If it still does not show, then it's possible that the save was created with a different region, or version of a ROM that uses a different save format and will only be compatible with the ROM version/region it was created with.