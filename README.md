# Sega Rally Championship (PS2) VR

An unofficial mod that lets you play **Sega Rally Championship for the PlayStation 2** (the 1995 arcade classic, from the bonus disc
bundled with the Japanese *Sega Rally 2006*, SLPM-62703) in virtual reality on PC. The program is a PlayStation 2 emulator written for VR:
it runs the original game and redraws every frame in true stereoscopic 3D, so you sit in the car at the driver's eye
and look into the corners with your head. Stages, cars and rules are the original game's; its HUD is shown on a panel
in front of you, and menus and loading screens on a virtual screen. You drive with the VR controllers or with a
steering wheel, with force feedback.

> A fan project, not affiliated with or endorsed by SEGA. "Sega Rally Championship" is a trademark of its owners.
> This repository does **not** contain the game, a PlayStation 2 BIOS or any part of them.

☕ **Enjoying this mod?** If you'd like to say thanks, you can buy me a coffee on [Ko-fi](https://ko-fi.com/migcar69). Every coffee keeps the next game coming to VR. Thank you!

More VR mods of flat games: [UnflatVR](https://unflatvr.com/), a directory of VR mods.

## Requirements

- **Your own copy of the game**: Sega Rally Championship, **Japanese PS2 release (SLPM-62703)**, as a disc image
  made from your disc: a `.cue`/`.bin` pair (recommended) or an `.iso`. Other releases are not supported.
  **Do not convert the `.bin` to `.iso`** (PowerISO and similar tools): the disc has thousands of padding sectors
  that the conversion drops, every file moves, and the game stays on a black screen. Use the `.cue`/`.bin` as it is.
- **Your own PlayStation 2 BIOS**, dumped from your console (a `.bin` file of **4 MB**, 4,194,304 bytes). It is not
  included and cannot be downloaded from here. A 512 KB file (e.g. `scph7502.bin`) is a PlayStation 1 BIOS and does
  not work; if the `bios` folder holds several files, the 4 MB one is used.
- Windows 10/11 64-bit, a DirectX 11 graphics card.
- A PC VR headset with an **OpenXR runtime** (SteamVR, or the Meta / Oculus PC app).
- To drive: the **VR controllers** (left stick to steer, triggers for throttle and brake), or a **steering wheel** (optional, see below).

## Installation

1. Download the zip from the [Releases](../../releases) page and extract it to a folder.
2. Create a folder `bios` inside it and copy your BIOS dump (`.bin`) there.
3. Copy your disc image into the main folder: the `.cue` and its `.bin`, or an `.iso`. The file names do not
   matter: the program takes the `.cue` it finds there (else the `.iso`, else the `.bin`).
4. If you use a steering wheel, connect it now (it is looked for only when the game starts).
5. Start SteamVR, turn on the headset, then run **`Play in VR.bat`**.

Game saves go on a memory card in `memcards\SegaRally.ps2`; it is created (already formatted) the first time.
`Resume last save (VR).bat` starts from your last save state (see the controls below).

The game is in Japanese, but its menus are easy to follow: Arcade, Championship, Time attack, Options.

## Controls: VR controllers

| VR controller | Game |
|---|---|
| Left stick | steering (analog), menus |
| Right trigger | accelerator (analog) |
| Left trigger | brake (analog) |
| Grips (left / right) | gear down / up (manual gearbox) |
| Y | change view |
| X | Start |
| B | Select |
| A | Cross (confirm) |
| X + B together | the game's system menu |
| Left stick click | **VR options** menu |
| Right stick click | save state (in `states\`) |
| Both stick clicks | recentre the seat on your head |

If a steering wheel is connected as well, the game takes its input from the one you are using: touch the controllers
and the wheel is ignored, turn the wheel and the controllers are.

Keyboard (window on the desktop): F5 saves a state, F12 recentres.

## Controls: steering wheel

The wheel is presented to the game as a **Logitech Driving Force** (the wheel the game supports), with force feedback.
Steering, pedals, paddles and the game's buttons work as on that wheel.

When the game starts the wheel turns by itself to both ends and back to the centre: it is the **start-up
calibration**, as the wheel does when it is plugged in. Leave it free until it stops.

**Thrustmaster T150** (its own layout): paddles = gear down / up, R3 = change view, **ST** = Start, **SE** = Select,
**ST held = VR options**, **SE held = save state**, **SE + ST together = the game's system menu**, PS button = take the
steering centre from where the wheel is now. Buttons 8 / 9 (as numbered in the controls configurator) = accelerator /
brake for players without pedals.

**Other wheels** (Thrustmaster TX, Logitech Driving Force GT, G29, ...): the buttons follow the Driving Force layout;
**Start held = VR options**, **Select held = save state**.

- **Logitech wheels**: install Logitech Gaming Software or G HUB and set the wheel's rotation to **900°** there; the
  steering travel you drive with is then chosen in the VR options (*Wheel rotation*).
- **H-pattern shifters** work with the game's manual gearbox: each gear position selects that gear (the game has 4
  gears: 5th and 6th are its 4th; neutral is neutral). A separate USB shifter (Thrustmaster TH8A ...) is found by
  itself. A shifter plugged into the wheel (Logitech G27, Driving Force Shifter on a G29 / G920, Fanatec ...) shows
  up as wheel buttons: assign its gears once in the controls configurator (*H-shifter: 1st gear* ... *6th*: put the
  lever in that gear).

## VR options

Open with the left stick click (wheel: Start held, ST on the T150). Stick or wheel D-pad: up / down to choose,
left / right to change, A to close. The choices are saved in `vr_options.txt`.

| Option | |
|---|---|
| World scale | how big the world looks (1.00x = measured) |
| HUD height | the panel with the game's HUD, up or down |
| HUD size | the size of that panel |
| Wheel rotation | steering travel from lock to lock (default *full*: the wheel's whole travel; 900°, 720°, 540° ... 180° add an end stop there) |
| Wheel force | strength of the steering forces |
| Bumps and vibration | x1 (the game's own) … x7: the knocks from the road. Wheels differ a lot: raise it if you feel nothing (a Driving Force GT may need x2 or more) |
| Minimum force | a floor under weak forces, for wheels with a dead zone in the motor |
| No-pedal buttons / Swap paddles/pedals | T150: which buttons accelerate / brake without pedals. Other wheels: swaps the paddles, the pedals and Start / Select, for wheels laid out the other way round |
| Recalibrate wheel | runs the start-up calibration again |

(The wheel items appear only when a wheel is connected.)

## Controls configurator

**`Configure wheel (desktop).bat`** sets up the steering wheel in a normal window, without the headset: Up / Down (keys
or the wheel's D-pad) to choose an action, Enter, then press the button, push the pedal or put the shifter in the gear
you want for it; Delete clears an action, *Save and exit* keeps your layout.

**`Configure controls (VR).bat`** is the same in VR, and also sets up the **VR controllers** (which can only be read
with the headset on): put on the headset, choose an action, then press the button on the VR controller or on the
wheel you want for it.

Your layout is saved in `controls.txt` and used by the game the next time it starts. Delete `controls.txt` to go back
to the default controls.

## License

The program is free to use. The OpenXR loader (`openxr_loader.dll`) is by the Khronos Group, Apache 2.0 license
(see `THIRD_PARTY_LICENSES.txt` in the zip). The game and the BIOS belong to their owners: do not share disc images
or BIOS files.
