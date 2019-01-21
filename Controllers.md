<!--- Reference Links --------->

[controls]: https://bit.ly/2LDZNzI
[nimbus]: https://www.amazon.com/SteelSeries-Nimbus-Wireless-Gaming-Controller/dp/B01AZC3III/
[nimbus-clamp]: https://www.amazon.com/TPFOON-Smartphone-Cellphone-Steelseries-Controller/dp/B07DLY5PB4/
[gamevice-iphone]: https://www.amazon.com/Gamevice-Controller-Gamepad-iPhone-Certified-Compatible/dp/B077LZJ679/
[gamevice-ipadpro]: https://www.amazon.com/Gamevice-Controller-Gamepad-12-9-inch-Certified-Accessories/dp/B01MFCXJZD/
[gamevice-ipadmini]: https://www.amazon.com/Controller-Gamepad-Gamevice-Certified-Accessories-Patented/dp/B01MR4VLJW/
[steam]: https://www.amazon.com/Steam-Controller-SteamOS/dp/B016KBVBCS/
[steam-BLE-firmware]: https://support.steampowered.com/kb_article.php?ref=7728-QESJ-4420

<!------------------------------>

```
ROUGH DRAFT : WIP
```

- **🎮 [ ✔︎ Supported Controllers](#supported-controllers)**
  - MFi Controllers
  - Steam Controller
  - iCade Controllers
- **🎮 [ ★ Recommended Controllers](#recommended-controllers)**
  - iOS (iPhone, iPad)
  - tvOS (Apple TV 4+)
- **[Controls](#controls)**
  - [MFi Controls](#controls)
  - iCade Controls  ·  *(coming later…)*

Supported Controllers
---------------------

## MFi Controllers
Certified MFi Controllers are the standard complying to Apple's Gamepad profile(s). They are the easiest and most compatible controllers to use not just for Provenance, but iOS and tvOS in general. However, due to Apple's shortsightedness, they lack a few buttons to be equivalent to any modern gaming standard (PS4, Xbox, etc…), leaving out Select, Start, L3, R3 for instance: 


1. pre-PSX Systems (systems without Trigger buttons): Using L2, R2 (Select, Start)
2. PSX, N64, and on… 
    1. MFi+ Combos
    2. Pause Menu
4. (iOS only) Select/Start Always On-Screen *Beta, not all systems supported*

[MFi Controls](#controls)

## Steam Controller
Valve's Steam Controller uses its own protocol different from MFi, and not a virtual keyboard hack like iCade types, but we can conform it to the MFi Extended Gamepad protocol and still obtain input from the extra buttons as a sort of MFi hybrid, however limited to use only within the app (cannot navigate the system such as MFi can do with tvOS).
<br><sub>⚠️&nbsp; Currently, Steam Controller will not reconnect automatically, requiring app relaunch.</sub>

#### Trackpad Modes:
- Button Mode (default): like d-pad, c-buttons
- Touch Mode: like touch analog

#### Stick Modes:
- Analog Mode (default)
- D-Pad Mode

```
L-Pad Toggle = ◉ L-Pad Click + ▶︎ (Back)
R-Pad Toggle = ◉ R-Pad Click + ◀︎ (Forward)
Stick Toggle = ◉ Stick Click + ◀︎ (Forward)
```

Currently, ▶︎ (Back) / Select  and ◀︎ (Forward) / Start will work with PSX, and N64 via MFi+ (full support coming later…)

- Requires [Steam Controller BLE firmware][steam-BLE-firmware] via Steam Beta program.
- [MFi] [Controls](#controls)

## iCade Controllers
Before MFi, there were various controllers using non-standardized virtual keyboard hacks to get gamepad input. Because of this they are not as fluid or as granular as you can get from MFi or a Steam controller as they are using key mappings and not variable numerical data (as would be needed for thumbstick coordinates and trigger sensitivity, etc… however they tend to have more buttons available. Another other drawback is that you cannot use two iCades simultaneously, as Apple only allows one 'keyboard' connected at a time…
<br><sub>⚠️&nbsp; iCade and MFi cannot currently be combined without bugs…</sub>

iCade Controllers Supported:
- 8bitdo N30 / 8bitdo F30
- 8bitdo SN30Pro / 8bitdo SF30 Pro
- 8bitdo Zero
- *List incomplete…*


Recommended Controllers
-----------------------

| Controller                 | iPhone | iPad | Apple TV | Type | Profile | Rating |
|----------------------------|---|---|---|---|---|----|
| GameVice: iPhone           | ● |   |   | MFi | Extended | ●●●◐○ |
| GameVice: iPad             |   | ● |   | MFi | Extended | ????? |
| SteelSeries Nimbus         | ○ | ● | ● | MFi | Extended | ●●●●◐ |
| SteelSeries Nimbus + Clamp | ● | ○ |   | MFi | Extended | ●●●●◐ |
| Steam Controller           | ○ | ● | ● | MFi | Extended+ | ●●●●◐ |
| Horipad                    | ○ | ● | ● | MFi | Extended | ●●◐○○ |


### MFi Controllers

#### iOS
- Form-fitting : 
  - [GameVice: iPhone][gamevice-iphone]
  - [GameVice: iPad Pro 12.9"][gamevice-ipadpro]
  - [GameVice: iPad Mini][gamevice-ipadmini]
  - [SteelSeries Nimbus][nimbus] + [clamp][nimbus-clamp]
- Standalone: 
  - [SteelSeries Nimbus][nimbus]

#### tvOS
- [SteelSeries Nimbus][nimbus]

### Steam Controller
 - [Steam Controller][steam]

### iCade Controllers
(coming…)

—later adding specific pros cons, retro nostalgia recommendations (8bitdo, etc)…

Controls
--------
A full list of mapped controls for Standard and Extended MFi gamepad profiles per system can be found in [MFi Controls][controls]. *iCade control maps coming later…*