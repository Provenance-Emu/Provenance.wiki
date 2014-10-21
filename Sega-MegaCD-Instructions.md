The current builds of Provenance will support Sega MegaCD games provided the setup is correct.

This is a temporary instruction for getting Sega MegaCD games to run while I work out how to present the feature nicely.

The Short Version
-----------------

You will need the correct BIOS files in Documents/BIOS, the ROM must be in ISO format and the music files must be in WAV format. The ISO and WAV files should be placed in the Documents folder.

If that didn't make much sense to you, read on.

Requirements
------------

The first thing that is required is a Sega MegaCD BIOS file. I won't distribute these files because, just like game ROMs as it is illegal to own them without dumping the BIOS from your own original hardware (but you're already doing that, right?). You will need the BIOS files for each region that you wish to play games from: Japan, USA and Europe. The files should be named like so:

- bios_CD_J.bin
- bios_CD_U.bin
- bios_CD_E.bin

Game ROMs must be in ISO format and have separate music files in WAV format. I believe Genesis Plus GX supports more formats (like combined music/ROM ISOs and BINs with .cue sheet files), but I have not yet implemented the support for them. 

You will need an application that allows you to access the file system for Provenance. I have used DiskAid for this purpose and it has worked well for me, you don't need to be jailbroken for this.

Instructions
------------

- Connect your iPhone/iPod/iPad (hereon referred to as 'device') to your computer and open DiskAid or your preferred file system access tool.
- Navigate to Provenance and find it's Documents folder.
- Create a new directory and call it `BIOS`
- Open the `BIOS` directory and transfer the Sega MegaCD BIOS files here.
![How the BIOS files should be placed](http://jamesaddyman.com/provenance/screenshots/segacd_instruction1.png)
- Go back to the Documents directory
- Transfer your ISO file and the WAV music files here.
- Disconnect your device
- Open Provenance and wait for a short while. Your Sega MegaCD game should appear under the `SegaCD` header. (This step may be slow on older devices so please be patient).
- You should now be able to play the game.