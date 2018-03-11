Sega Mega CD is fully supported in Provenance since version 1.1, however there are a few caveats to get it to work, which (for mostly legal reasons) couldn't be included in the app itself.

BIOS Files
----------

You will need the correct BIOS files in `BIOS/com.provenance.segacd/`. You can find the BIOS files at your favourite ROM site.

The requires BIOS for Mega CD are:

- `bios_CD_U.bin` (US)
- `bios_CD_E.bin` (Europe)
- `bios_CD_J.bin` (Japan)

If the files you have aren't named exactly as above, rename them to match.

ROMS
-----

Any Sega CD roms must be a cue sheet + binary image (two files, one .cue and .bin/.img, etc). ISO's with separate music files are not supported.

Eg. A Sonic CD rom would look like:

- SonicCD.cue
- SonicCD.bin

The .cue file is a cuesheet. It contains information about the audio tracks on the CDROM and a reference to the binary CDROM image (the .bin file).

Importing Games
---------------

You will need an application that allows you to access the file system for Provenance. I have used DiskAid for this purpose and it has worked well for me, you don't need to be jailbroken for this.

- Open Provenance on your device.
- Start the Web Server (press the `+` button in the top right of the game library).
- Create a new directory and call it `BIOS` if it doesn't already exist.
- Inside `BIOS` create a new directory called `com.provenance.segacd` if it doesn't already exist.
- Open the `com.provenance.segacd` directory and transfer the Sega MegaCD BIOS files here (remember to name them as they are shown above).
- Return to the root of the Web UI.
- Transfer your zipped ROM (.cue and .bin inside a zip file) into the `roms` folder (create it if it's not there) as you would with other games.
- Once the transfer completes you can stop the Web Server.
- After a short while, (it may take some time to extract the zip archive), your Sega MegaCD game should appear under the `Sega CD` header. (This step may be slow on older devices so please be patient).
    - You may be presented with an alert telling you that Provenance was unable to determine the correct system for this ROM. If this happens, press the "let's fix it" button. You will be taken to the `Solve Conflicts` screen. Select the ROM you're trying to import and you should be presented with a choice of systems. Choose the correct system for this game. This happens because Provenance is currently unable to tell which system a CD-Based ROM should be imported to. 
- You should now be able to play the game.

Please create an issue if you encounter any problems.