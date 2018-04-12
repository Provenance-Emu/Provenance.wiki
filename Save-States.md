# What are they and how do they differ from Battery Saves?
Save states are 'snapshots' of a game's progress. Save states differ from the save functionality built into most games (Battery Saves) — because they are produced by the emulator itself, they carry none of the limitations that the game or console may otherwise impose. You can create any number of save states you like, as frequently as you like, and loading them will take you back to precisely where you were in the game when they were taken (even in the middle of a battle or cut-scene).

You may use a game's built-in save mechanism instead of or in addition to save states, if you like, however: — **Be aware that save state compatibility between updates is _NOT_ a guarantee as they can break due to changes in an emulator core implementation.**

# Automatic save states
Provenance automatically creates a save state whenever the app is backgrounded, or when you return to the Game Library. The next time you run the game, you will have the option of re-loading from the most recent automatic save state or not. (If you don't see this, you may have already told it not to display the dialogue anymore.) The option to auto-load a save state is in the Settings menu.

# Creating Manual Save States
To create a save state, press the menu button while playing a game. Choose the Save States option. From here you can press the `+` button to create a new save state. You can also tap on an existing save state and choose to overwrite that state with a new one. This cannot be undone, so be sure that you either backup the save state before doing this if you wish to keep it.

# Loading a Save State
To load from an existing save state, press the menu button after loading a ROM. Here you will find all of the save states you've manually created, as well as the automatic states. Tapping on a save state will present a menu allowing you to load the state.

# Deleting Save States
From the Save States screen, tap on an existing state and choose Delete from the menu. This cannot be undone, so be sure to backup the save if you want to keep it before deleting it from Provenance.

# ⚠️ Important Notes
Save states are generally limited to the emulator core they were created with — if you change cores, your old save states will no longer work. If an emulator core is updated by an app update, there is a possibility that save states may not be compatible with the new version if it changed the way it handles save states.

This should also be considered when exporting save states and attempting to play them in another emulator -- unless the other emulator is exactly the same core and version, it is highly unlikely that the save state will work. For this case, battery saves should be used.

<sub>- This guide is based on the one written for [Open Emu](https://github.com/OpenEmu/OpenEmu/wiki/User-guide:-Save-states), with minor adjustments/additions to tailor it for Provenance</sub>