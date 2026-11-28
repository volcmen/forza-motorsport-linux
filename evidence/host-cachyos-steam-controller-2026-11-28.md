<!--
SPDX-FileCopyrightText: 2026 Forza Motorsport Linux tools contributors
SPDX-License-Identifier: GPL-3.0-or-later
-->

# CachyOS host and Steam Controller validation — 2026-11-28

This record covers a contributor's physical CachyOS desktop running the
published **v0.3.0-preview.2** composed artifacts through native Steam on
2026-11-27 and 2026-11-28. It records two problems found on the way to a working
session and the workarounds that resolved them:

- the game exited about 35 seconds after the splash screen until Xbox sign-in
  was completed with `xodus-cli login`;
- a Steam Controller used through Steam Input appeared as **Unknown Device**
  with only Fanatec wheel layouts, until two launch-option variables were
  added.

With both resolved, the Steam Controller worked in **all menus** and in
**several races across more than one game mode**, including Career. This is
one host. It does not change the project's Arch Linux/SteamOS validation target,
and it is not a `./setup composed` qualification. The controller workaround is
an opt-in launch-option change, not a proposed default.

## Environment and runtime identity

| Item | Observed value |
| --- | --- |
| Desktop | CachyOS Linux (`ID=cachyos`, `ID_LIKE=arch`), KDE Plasma 6.8.3 Wayland session; native Steam |
| Kernel | `7.3.5-2-cachyos` |
| CPU | AMD Ryzen 5 7600 |
| GPU | NVIDIA GeForce RTX 3070 (8 GiB) |
| Linux GPU driver | NVIDIA `620.73.04`, open kernel modules |
| Steam runtime | SteamLinuxRuntime_4 `4.0.20261021.265997`, pressure-vessel `0.20261007.0` |
| Game | Steam AppID `2440510`, build `18920732` |
| Compatibility tool | `GE-Proton11-3-FM` from `GE-Proton11-3-FM-composed-preview.tar.gz` |
| User bundle | `forza-composed-user-bundle-v1.tar.zst` |
| Repository | `9a9fe9c45c39f648379cb9a4776845bce98e36c6` (`v0.3.0-preview.2` plus one documentation commit) |
| Controller | Steam Controller with its USB wireless receiver; Steam Input enabled |

The downloaded archives matched the pinned release digests:

```text
59792b23cfc40474764c379c4c91c255781afe8fc949f5aa614b012034784b76  GE-Proton11-3-FM-composed-preview.tar.gz
54a74fb48fccb3e6eb16cb83ff79962068f8a47cec95b9ccad8f26955a596f73  forza-composed-user-bundle-v1.tar.zst
```

### Installation method

`./setup` correctly rejects this host because `ID=cachyos` is outside the
Arch/SteamOS target. The equivalent steps were therefore performed by hand
from the same artifacts:

1. The tool archive was extracted into Steam's `compatibilitytools.d`. Its four
   managed files (`xgameruntime.so`, `xgameruntime.dll`, `mountmgr.sys` and
   `windows.gaming.input.dll`) matched
   [`manifests/composed-v2.json`](../manifests/composed-v2.json) before and
   after the copy.
2. The user bundle passed the repository's own bundle-root verification, then
   `scripts/install-user` installed the launcher, Doctor, Xodus service, CLI,
   overlay and user unit. `systemd-analyze --user verify` passed.
3. An existing prefix created by a different Proton build was moved aside.
   Steam created a new prefix with `GE-Proton11-3-FM`. The licensed
   `xgameruntime.dll` from another GDK title in the same Steam library was
   copied into that prefix as `xgameruntime.dll.threading`. The XGameRuntime
   shim reported it loaded as native.

No `./setup composed` transaction or recovery records exist on this host. As a
result, Doctor reports `FAIL controller and mountmgr known-build states:
unrecognized or unavailable`, even though the tool and prefix copies of
`windows.gaming.input.dll` and `mountmgr.sys` match the composed manifest
digests. All other Doctor checks passed.

## Finding 1: crash after the splash screen without Xbox sign-in

### Symptom

Each launch showed the Turn 10 splash and exited about 35 seconds later. The
game wrote `CrashReport.xml` with `Reason="Unhandled Exception"` and
`UIScene="Splash"`. The same exit reproduced with the NVIDIA GPU and with the
integrated AMD GPU through RADV (`VK_ICD_FILENAMES`), so the graphics driver
was not the cause.

### Diagnosis

- A full Proton trace contained hundreds of thousands of
  `EXCEPTION_ILLEGAL_INSTRUCTION` events from the game executable. The game's
  own vectored handler resumed every one of them; they are not the crash and
  can be ignored when reading these logs.
- The single unhandled exception was a page fault in `combase`
  (`PropVariantCopy`), called from the built-in `xgameruntime` module's
  `AsyncInfo::async_info_callback`. An asynchronous Xbox operation completed
  with an unusable result.
- At the same second, the Xodus service logged:

  ```text
  ERROR xodus_service::connection::xml] Failed parsing message: entry not found
  ```

- The Secret Service contained Xodus `device-tokens` and `dev_license` items
  but no `user-tokens` item. The account had never been signed in through
  Xodus on this host.

### Resolution

Running `xodus-cli login` from the installed native path, as described in the
Install guide's "Finish, authenticate, then attempt the game" step, showed
"contacting the Xbox network", completed sign-in and stored the user token.
The next launch loaded the profile and main menu, a Career race was played, and
the game exited normally.

During every later session, Xodus logged an HTTP 400 rejection from the Xbox
Notification Service. Incoming invite notifications are already documented as
unsupported; this did not affect play.

## Finding 2: Steam Controller shown as Unknown Device

### Symptom

With the default launch options, Steam's overlay and controller configuration
worked (Steam Input enabled, layout "Official Layout for Forza Motorsport -
Gamepad With Joystick Trackpad"), and the Steam button opened the overlay. In
the game, Settings → Input showed bindings such as `Unknown Device: Axis 2` and
offered only **Fanatec ClubSport V1**, **Fanatec ClubSport V1 Xbox Mode** and
**Fanatec ClubSport V2 Universal Hub for Xbox** layouts. Driving required the
keyboard.

### Diagnosis

Traces used `WINEDEBUG=+hid`, then `+input`.

1. **Two controllers reached the game.** Wine created XInput devices for both
   Steam Input's virtual gamepad (`28DE:11FF`) and the Steam Controller's raw
   USB HID interfaces (`28DE:1304`). Steam's `virtualgamepadinfo.txt` listed
   the physical controller as `28DE:1302`.
2. **Hiding the raw interfaces worked, but was not enough.** Adding
   `SDL_GAMECONTROLLER_IGNORE_DEVICES=0x28DE/0x1302,0x28DE/0x1304` made
   `winebus` log `ignoring {vid 28de, pid 1304, ...}, in SDL ignore list` for
   every raw interface. Only `28DE:11FF` remained, yet the game still showed
   Unknown Device and wheel layouts.
3. **The game reads controller identity from Windows.Gaming.Input.** With
   `+input`, the game enumerated `RawGameController` objects, called
   `NonRoamableId`, then read `HardwareVendorId`/`HardwareProductId`. The
   virtual pad reported Valve's `28DE:11FF`. A keyboard's joystick-capable HID
   interface (`3434:0610`) also appeared as a second `RawGameController`.
4. **A `SteamVirtualGamepadInfo` override was rejected.** A replacement file
   reporting `045E:028E` affects only the `NonRoamableId` string. In that run
   the game stopped progressing at the safety-warning screen. The approach was
   abandoned and is not recommended.

The `wine_provider_get_NonRoamableId ... stub!` FIXME line appears on every
call in this build, including successful ones. It is not evidence of a
failure.

### Resolution

Two variables placed before the project's printed launch options resolved it:

```text
PROTON_SPOOF_STEAMINPUT_VIDPID=1 SDL_GAMECONTROLLER_IGNORE_DEVICES=0x28DE/0x1302,0x28DE/0x1304,0x3434/0x0610 <printed launch options> %command%
```

- `PROTON_SPOOF_STEAMINPUT_VIDPID=1` made `winebus` log `HACK: spoofing Steam
  Input controller vid / pid.` The provider path became
  `hid#vid_045e&pid_028e&xi_00`, and Windows.Gaming.Input created both a
  `Gamepad` and a `RawGameController` for it. Because that path keeps the
  `&XI_` marker, the existing identity code still runs.
- `SDL_GAMECONTROLLER_IGNORE_DEVICES` hid the Steam Controller's raw
  interfaces and this host's keyboard joystick interface. `0x3434/0x0610` is
  specific to that keyboard and should not be copied by other users unless the
  same device appears in their traces.

With these options the Steam Controller was recognized as a gamepad, navigated
all menus, and drove several races across more than one game mode, including
Career. The spoof variable and the keyboard ignore entry were added in the same
test, so which of them was required was not isolated.

## Proposed Troubleshooting wiki entries

The contributing guide keeps player guides in the GitHub Wiki, so these are
proposed text, not repository guides.

**Game exits about 35 seconds after the splash screen.** If the Xodus journal
shows `Failed parsing message: entry not found` at the moment of exit, Xodus
has no stored user token. Run `xodus-cli login` from the installed native path
(or the SteamOS Flatpak `login` command), complete sign-in yourself, then launch
again. Do not post authentication output or tokens.

**Controller works in Steam's overlay but the game shows Unknown Device or only
wheel layouts.** With Steam Input enabled, check a `WINEDEBUG=+hid` trace for
devices besides `28DE:11FF`. As an opt-in workaround validated on one host with
a Steam Controller, prefix the printed launch options with
`PROTON_SPOOF_STEAMINPUT_VIDPID=1` and an
`SDL_GAMECONTROLLER_IGNORE_DEVICES` list naming the controller's raw
`VID/PID` pairs. Remove both variables before disabling Steam Input: the
ignore list would otherwise hide the controller's own interfaces.

## Limits and retained evidence

Not tested: controller hotplug, rumble or haptics, gyro, play with Steam Input
disabled, other controller models, explicit Invite/Join, long sessions,
suspend/resume, a `./setup composed` installation, or a physical Steam Deck. The
spoof variable applies to every Steam Input virtual pad in the session. Two
early exits during the controller experiments were not reproduced afterwards,
and their cause was not isolated.

Screenshots, Proton and journal logs, and crash reports remain local. This
record publishes no account identifiers, credentials, tokens, game files or
proprietary binaries.
