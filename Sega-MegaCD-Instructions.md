Sega Mega CD is fully supported in Provenance since version 1.1, however there are a few caveats to get it to work, which (for mostly legal reasons) couldn't be included in the app itself.

BIOS Files
----------

You will need the correct BIOS files in `Documents/BIOS/com.provenance.segacd/`. You can find the BIOS files at your favourite ROM site.

The requires BIOS for Mega CD are:

- bios_CD_U.bin (US)
- bios_CD_E.bin (Europe)
- bios_CD_J.bin (Japan)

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
- Connect your device to your computer and open DiskAid or your preferred file system access tool.
- Navigate to Provenance and find it's Documents folder.
- Create a new directory and call it `BIOS`.
- Inside `BIOS` create a new directory called `com.provenance.segacd`.
- Open the `com.provenance.segacd` directory and transfer the Sega MegaCD BIOS files here (remember to name them as they are shown above).
- Go back to the Documents directory
- Transfer your zipped ROM (.cue and .bin inside a zip file) into the `roms` folder (create it if it's not there) as you would with other games.
- Disconnect your device after the transfer is complete.
- After a short while, (it may take some time to extract the zip archive), your Sega MegaCD game should appear under the `Sega CD` header. (This step may be slow on older devices so please be patient).
- You should now be able to play the game.

Please create an issue if you encounter any problems.