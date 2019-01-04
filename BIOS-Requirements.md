<!--- Reference Links --------->

[wiki]: https://github.com/Provenance-Emu/Provenance/wiki
[installing]: https://github.com/Provenance-Emu/Provenance/wiki/Installing-Provenance
[importing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs
[multi-file-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs#multi-disc-games
[multi-disc-games]: https://github.com/Provenance-Emu/Provenance/wiki/Formatting-ROMs#multi-disc-games
[customizing-roms]: https://github.com/Provenance-Emu/Provenance/wiki/Customizing-ROMs
[restoring-files]: https://github.com/Provenance-Emu/Provenance/wiki/Restoring-Files

[importing-roms-uploading]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs#uploading
[importing-roms-webui]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs#web-server-ui
[importing-roms-webdav]: https://github.com/Provenance-Emu/Provenance/wiki/Importing-ROMs#webdav-clients

[issues-usage]: https://github.com/Provenance-Emu/Provenance/wiki/Issues-Usage
[releases-roadmap]: https://github.com/Provenance-Emu/Provenance/milestones?direction=asc&sort=title&state=open

[discord-general]: https://discord.gg/4TK7PU5
[discord-help]: https://discord.gg/NhzgrXh
[twitter]: https://twitter.com/provenanceapp
[redump]: http://redump.org

[unarchiver]: https://theunarchiver.com
[archiver]: http://www.kekaosx.com

<!------------------------------>

In Provenance, certain emulator cores require *specific* BIOS files in order to play.
- ✅&nbsp; **[Systems](#systems)** requiring/utilizing BIOS
- ℹ️&nbsp; **[Specifications](#specifications)** per System
- 🛃&nbsp; **[Importing](#importing)** BIOS files

----

<sup>⚠️&nbsp; DO NOT ask us where to obtain BIOS files. Distributing BIOS files violates copyright law.</sup><br>
<sup>⚠️&nbsp; Filenames are arbitrary as long as the MD5's match. Provenance will rename files on import if they match by MD5.</sup><br>

### Systems

BIOS:&nbsp;&nbsp;&nbsp; ✅ = &nbsp;Required &nbsp;&nbsp;&nbsp; 🔶 = &nbsp;Optional
 
| Manufacturer | System                                              | BIOS |
|--------------|-----------------------------------------------------|------|
| Atari        | 2600                                                |      |
|              |[5200](#atari-5200)                                  | ✅   |
|              | 7800                                                |      |
|              |[Lynx](#atari-lynx)                                  | ✅   |
|              | Jaguar                                              |      |
| Bandai       | WonderSwan                                          |      |
|              | WonderSwan Color                                    |      |
| NEC          | PC Engine / TurboGrafx-16                           |      |
|              |[PC Engine Super CD-ROM² System / TurboGrafx-CD](#nec-pc-engine-cd-rom-system--turbografx-cd)| ✅   |
|              | PC Engine SuperGrafx                                |      |
|              |[PC-FX](#nec-pc-fx)                                  | ✅   |
| Nintendo     | Nintendo Entertainment System / Famicom             |      |
|              |[Famicom Disk System](#nintendo-famicom-disk-system) | ✅   |
|              | Game Boy                                            |      |
|              | Super Nintendo Entertainment System / Super Famicom |      |
|              | Game Boy Color                                      |      |
|              | Virtual Boy                                         |      |
|              | Nintendo 64                                         |      |
|              | [Game Boy Advance](#nintendo-game-boy-advance)      | 🔶   |
|              | Pokemon mini                                        |      |
| Sega         | SG-1000                                             |      | 
|              | Master System                                       |      |
|              | Genesis / Mega Drive                                |      |
|              | Game Gear                                           |      |
|              |[Sega CD / Mega CD](#sega-cd--mega-cd)               | ✅×3 |
|              | 32X                                                 |      |
|              |[Saturn](#sega-saturn)                               | ✅×3 |
| SNK          | Neo Geo Pocket                                      |      |
|              | Neo Geo Pocket Color                                |      |
| Sony         |[PlayStation](#sony-playstation)                     | ✅×3 |

## Specifications


### Atari 5200
| Filename   | MD5 Hash |
| ---------- | -------- |
| `5200.rom` | 281f20ea4320404ec820fb7ec0693b38 |

### Atari Lynx
| Filename   | MD5 Hash |
| ---------- | -------- |
| `lynxboot.img` | fcd403db69f54290b51035d82f835e7b |


### Nintendo Famicom Disk System 
| Filename      | MD5 Hash |
| ------------- | -------- |
| `disksys.rom` | ca30b50f880eb660a320674ed365ef7a |

### Nintendo Game Boy Advance
| Filename      | MD5 Hash |
| ------------- | -------- |
| `gba.bios` | a860e8c0b6d573d191e4ec7db1b1e4f6 |

<sup>&nbsp; Game Boy Advance BIOS is optional.</sup>

### NEC PC Engine Super CD-ROM² System / TurboGrafx-CD
| Filename       | MD5 Hash |
| -------------- | -------- |
| `syscard3.pce` | ff1a674273fe3540ccef576376407d1d |


### NEC PC-FX
| Filename       | MD5 Hash |
| -------------- | -------- |
| `pcfx.rom` | 08e36edbea28a017f79f8d4f7ff9b6d7 |


### Sega CD / Mega CD
| Filename | BIOS Name / Version | Region | MD5 Hash |
| -------- | ------ | ------ | ------ |
| `bios_CD_U.bin` | Sega CD Model 1 (US 921011) BIOS 1.10  | US     | 2efd74e3232ff260e371b99f84024f7f |
| `bios_CD_E.bin` | Mega-CD Model 1 (EU 921027) BIOS 1.00  | Europe | e66fa1dc5820d254611fdcdba0662372 |
| `bios_CD_J.bin` | Mega-CD Model 1 (JP 911217) BIOS 1.00p | Japan  | 278a9397d192149e84e820ac621a8edd |

<sup>&nbsp; All 3 BIOS are required.</sup>

### Sega Saturn
| Filename | BIOS Name / Version | Region | MD5 Hash |
| -------- | ------ | ------ | ------ |
| `saturn_bios.bin ` | Sega Saturn BIOS v1.00 | Japan / US     | af5828fdff51384f99b3c4926be27762 |
| `mpr-17933.bin` | Sega Saturn BIOS v1.01a | Europe | 3240872c70984b6cbfda1586cab68dbe |
| `sega_101.bin` |Sega Saturn BIOS v1.01 | Japan  | 85ec9ca47d8f6807718151cbcca8b964 |

<sup>&nbsp; All 3 BIOS are required. Filenames online may vary. If the MD5s match, Provenance will correctly rename for you on import.</sup>

### Sony PlayStation
| Filename | BIOS Name / Version | Region | MD5 Hash |
| -------- | ------------------- | ------ | -------- |
| `scph5500.bin` | SCPH-5500 / v3.0J | Japan  | `8dd7d5296a650fac7319bce665a6a53c` |
| `scph5501.bin` | SCPH-5501 / v3.0A |  USA   | `490f666e1afb15b7362b406ed1cea246` |
| `scph5502.bin` | SCPH-5502 / v3.0E | Europe | `32736f17079d0b2b7024407c39bd3050` |

<sup>&nbsp; All 3 BIOS are required for the mednafen core.</sup>


## Importing
BIOS files are imported exactly the same as ROMs: [Importing ROMs][importing-roms]. When you have the correct BIOS successfully imported they will shown in Settings → Cores, otherwise they show as missing/red/required, otherwise you have the wrong files. You need the exact ROMs files matching the md5 hashes above. 

### MD5
Though not required, you can verify the md5 hashes of your files to be certain. To obtain the md5 hash checksum of your BIOS files, you can use `md5 [path to file, or drag and drop file here]` in Terminal. Check that it matches the md5 hash of the file listed above.

<sub>Alternatively, BIOS files can be force [uploaded][importing-roms-uploading] manually into `/BIOS/com.provenance.[system]` via [WebUI][importing-roms-webui] or [WebDav][importing-roms-webdav], and via Apple Files app (iOS only).</sub><br>