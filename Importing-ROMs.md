Using Built-in Web Server
-----------------------
- Now you can easily upload ROMs to your device.
- Connect to a wireless network that your computer is also on.
- Go to Settings in the app and select the Import/Export Game Saves & ROMs option.
- Visit the local website the pop-up dialog tells you to visit.
- Go into the roms/ directory and upload your ROMs.
- Enjoy!

### WebDav ###
When starting the built in web server from the instructions above, a WebDav server is also start.
Point any WebDav client to the ip address at port 81.
Apple TV has an option in settings to have the WebDav server always running in the background to avoid having to always manually start it.

OS X Finder has WebDav capabilities built-in. Go to Finder from the OS X menu bar, 'Go' -> 'Connect to server...'.
Enter `http://deviceip:81`, connect as guest, and Finder will mount Provenance as a new drive.
You can then Drag and Drop files back and forth, including folders which you can't do with the Web server.

Downloading from Safari
-----------------------

- Navigate to your favourite ROM site and find your ROM and download it.
- When the download is complete, Safari will show a screen with the ROM file in the centre and two buttons at the top "Open in..." and "Open in <appname>".
- Select "Open in..." and choose Provenance from the list of apps that appear.
- The ROM will be imported automatically.

Using a Tool Like DiskAid or iExplore (Instructions for DiskAid, but should be easy to apply to other tools)
------------------------------------------------------------------------------------------------------------

- Open Provenance on your device.
- Connect your device to your computer and open DiskAid.
- Navigate to the apps sections and find and select Provenance.
- Navigate to `Documents/roms` (if the `roms` folder doesn't exist inside `Documents`, create it).
- Drag your ROMs into the `roms` folder.
- Once a ROM is finished copying it will be extracted (if zipped) and imported automatically.

Using iTunes
------------

iTunes File Sharing support is currently broken, it'll be fixed shortly. When it's working again it'll be very similar to the instructions above for using a tool like DiskAid.

Using iCloud Drive
------------

- Upload your ROMs to iCloud Drive through icloud.com or through iCloud Drive within OS X.
- Open iCloud Drive on your iOS device and browse to your ROM directory.
- Tap the Info icon ("i") to the right of the ROM and tap the Share icon.
- Locate the Copy to Provenance option and tap on it. This will automatically download the ROM to the directory used by Provenance. The ROM will be automatically categorized by system and the cover art will automatically download as well.

Multi-File ROMS
---------------

Some ROMs consist of multiple files, such as CD-based ROMs for Sega MegaCD. When importing these ROMs into Provenance make sure they are always contained together in a ZIP or 7zip archive, or else they will not be imported correctly.

Multi-Disc CD Games
---------------

Games that have multiple CDs must be accompanied by a m3u file that matches the name of the first disc.
`Final Fantasy VII (USA) (Disc 1).cue` would require a m3u named `Final Fantasy VII (USA).m3u`.

The .m3u is a basic plain text file with the following format,
    ```
    Final Fantasy VII (USA) (Disc 1).cue
    Final Fantasy VII (USA) (Disc 2).cue
    Final Fantasy VII (USA) (Disc 3).cue
    ```
If you have already imported a multi-cd game, you can copy your newly created .m3u file into the same directory as the CD bin/cues.

Use either the Web WWW or WebDav server to upload the file. (Instrunctions)[https://github.com/jasarien/Provenance/wiki/Importing-ROMs#using-built-in-web-server]

In the example given about, that would be `com.provenance.psx/Final Fantasy VII (USA).m3u`