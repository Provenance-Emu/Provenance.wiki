# Known Issues

- PlayStation games may start in slow speed rather than normal. This issue is being investigated. For now, the work around is to choose normal speed from the menu after starting the game. 
- Using the CRT filter with PlayStation emulation will cause performance reductions on certain hardware. It is not recommended to use the CRT filter with PlayStation emulation.
- The L2 and R2 buttons do not appear on the on-screen touch controls, but are mapped to the shoulder buttons on an MFi controller. It is recommended that an MFi controller is used when playing PSX ROMs.

# BIOS
Playstation support in Provenance requires that 3 BIOS ROMs are installed. The 3 files required are:

- scph5500.bin (MD5 = 8dd7d5296a650fac7319bce665a6a53c)
- scph5501.bin (MD5 = 1e68c231d0896b7eadcad1d7d8e76129)
- scph5502.bin (MD5 = e56ec1b027e2fe8a49217d9678f7f6bb)

You will need to obtain copies of these BIOS ROMs by yourself, they cannot be distributed here for copyright reasons.

Once you have these files, upload them into the `/roms/` folder using the built-in webserver in Provenance, just like you would with game ROMs. Provided you have the correct files, their MD5s should be matched and they will be copied into the correct place.

If they do not automatically copy into the right place, or they appear as Genesis ROMs in the library, then it's likely you do not have the correct files.

if you're sure they're the correct files but they still do not auto import, you can manually copy them into `/BIOS/com.provenance.psx/` yourself.

# Importing ROMs
Any Playstation ROMs must be a cue sheet + binary images (eg. one `.cue` and one or more `.bin`/`.img` files, etc). ISO's with separate music files are not supported.

**They must be imported as a zip archive so that all files are imported together.**

Eg. Oddworld - Abe's Oddysee comprises `Oddworld - Abe's Oddysee (USA) (v1.1).bin` & `Oddworld - Abe's Oddysee (USA) (v1.1).cue`.

The .cue file is a cuesheet. It contains information about the audio tracks on the CDROM and a reference to the binary CDROM image (the .bin file).

The content of a cuesheet looks like:
```
FILE "Oddworld - Abe's Oddysee (USA) (v1.1).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```
Notice that the `FILE` entry must match the filename of the binary image exactly. A Playstation game may have multiple binary files. One such example is this Tomb Raider 2 ROM with the following cuesheet:

```
FILE "Tomb Raider II - Starring Lara Croft (USA) (v1.3) (Track 01).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
FILE "Tomb Raider II - Starring Lara Croft (USA) (v1.3) (Track 02).bin" BINARY
  TRACK 02 AUDIO
    INDEX 00 00:00:00
    INDEX 01 00:02:00

...snip...

FILE "Tomb Raider II - Starring Lara Croft (USA) (v1.3) (Track 61).bin" BINARY
  TRACK 61 AUDIO
    INDEX 00 00:00:00
    INDEX 01 00:02:00
```

There should only be one `.cue` file and one or more binary image.

They should auto import, but if they don't just move them into the `/com.provenance.psx/ folder manually.

# Conflicts

Since Provenance now supports multiple systems that use CD-Based ROMs, it's likely that you'll get a conflict on import. This means that Provenance was unable to determine which system the CD-Based ROM should be imported to.
Unfortunately, due to a bug in the importer, there is currently no notification that a conflict has occurred. If you don't see your newly imported ROM appear in the library after the import, go to Provenance's settings within the app, and go to the Manage Conflicts section. You should see your game listed here (it might be listed multiple times if it's made of multiple files). Tap each name and choose which system to manually import it to.

# Multi-Disc Games

Multi-Disc Games such as Final Fantasy 7, Resident Evil 2, etc. are not currently fully supported. They will import as separate games in the library and will not share save files. This means that progression through these games is not currently possible -- even if each disc is playable individually, since the saves will not be read. (It may be possible if save files are modified by hand, if you know exactly what you're doing, but this is by no means a solution).

Multi-Disc support should be prioritised for a future version.