BIOS
-----

Famicom Disk System requires a BIOS in order to run ROMs. 

- Acquire a Famicom Disk System BIOS
- Name it `disksys.rom`
- Start the WebServer in ProvenanceX (press the + button in the Game Library)
- Create a folder named `BIOS` if it doesn't already exist
- Inside `BIOS` create another folder named `com.provenance.fds`
- Upload the Famicom BIOS into this folder.

Importing ROMs
--------------

Fortunately, since Famicom games are small (in comparison to other CD-based ROMs that require a BIOS), they are single files which can be imported in the same was as any other ROM. Just start the WebServer and upload it to the `roms` folder and wait for it to import.

Swapping Disk Sides
-------------------

Some games require that the disk side be swapped. When this is required, the game will prompt, with a message like "Insert Side B". When you see this, press the menu button, followed by the "Swap Disk" button. The game should swap the disks and then carry on.