<!--
SPDX-FileCopyrightText: 2026 Forza Motorsport Linux tools contributors
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Steam Deck GNOME runtime requalification — 2026-11-28

This record covers a contributor's physical **Steam Deck OLED** following the
published **v0.3.0-preview.2** composed install steps on 2026-11-28. The
documented Flatpak install moved the shared GNOME 50 runtime past the commit
pinned in [`manifests/composed-v2.json`](../manifests/composed-v2.json). The
preview's own Finish, resume and rollback paths reject that runtime. This
record checks the unchanged preview app on the new runtime so the pin can be
reviewed.

No `./setup composed prepare` or `finish` was run. No Steam setting, compatibility
tool or launch option was changed. The game was not launched. This record
establishes **nothing about gameplay, controllers or performance on a Deck**.

## Environment

| Item | Observed value |
| --- | --- |
| Device | Steam Deck OLED (DMI product `Galileo`) |
| SteamOS | `3.9.5`, build `20261023.100`, `stable` branch; OS left read-only |
| Kernel | `7.2.7-valve2-2-neptune-72-g31504582a073` |
| Desktop | Desktop Mode, KDE Plasma `6.7.3`, Wayland session |
| Flatpak | `1.18.4`, user installation |
| Secret Service | Existing KDE Wallet; no other credential daemon |
| Game | AppID `2440510`, build `18920732`, additional library on microSD (ext4) |
| Repository | `v0.3.0-preview.2` (`b83271b2fd3e7ca95a397241a10ce5d6ff18c08a`) |

## Install steps reached

| Step from the Install guide | Result |
| --- | --- |
| `./setup platform-check` | Passed; only the two expected composed-preview and Deck-gameplay warnings. Additional microSD library, one existing prefix, 52 GiB free on the game filesystem and 31 GiB in the Steam tools root |
| Download the three release assets and `sha256sum --check` | All three `OK` against the digests in the Install guide |
| Extract the user bundle | Done; the tool archive was not extracted by hand |
| `flatpak install --user flathub org.gnome.Platform/x86_64/50` | Skipped by Flatpak: already installed, at the pinned commit `0bd5091046708e64bc882e8349877cfbae713f6a1e2d0487a5f10af820a2d792` |
| `flatpak install --user artifacts/forza-xodus-preview.flatpak` | App installed at the pinned commit `3be904e7171998b0a30b8c54d820c96ff0c3c3dba914824418d403f72c48b49c`. In the same transaction Flatpak **updated the installed runtime** before installing the app |
| `./setup composed plan` / `prepare` | **Not run.** It was stopped deliberately because Finish would refuse the updated runtime and leave an unfinished transaction |

Flatpak also printed `flatpak:ERROR:../flatpak/app/flatpak-main.c:872:flatpak_run:
assertion failed: (!success || error == NULL)` after the install completed. It printed the same
line after a `flatpak info` query. The requested operations had completed
and reported their results first.

## Runtime change

| | Commit | Build subject | Date |
| --- | --- | --- | --- |
| Pinned `tested_runtime_commit` | `0bd5091046708e64bc882e8349877cfbae713f6a1e2d0487a5f10af820a2d792` | — | 2026-10-03 |
| Installed after the app bundle | `ac43a2a40ddb855048f7d8e42c1cfd6ae2d0ad7d88b09939f5dc371a3735f464` | `Build of the GNOME Runtime from: 50.6-22-g5931fffb5` | 2026-11-25 |

Both are Flathub's `org.gnome.Platform/x86_64/50` branch. The new commit's parent is
`586747ee14069a04d9cb8a39909501cd0f792e1718d244b32ce6d33c288184c6`. Inside the
sandbox the runtime reports `VERSION_ID="50"`.

The check in `_gui_check` (`forza_bootstrap/composed_setup.py`) compares the
installed runtime with `tested_runtime_commit` and stops with *"GNOME runtime
differs from the tested deployment; qualify the update before changing the
preview manifest"*. Because the Install guide's own app install performs this
update, a fresh install on a host with a current Flathub remote can reach
Prepare but cannot complete Finish. The runtime was **not downgraded** and no
manifest or hash was edited on this device.

## App checks on the new runtime

The app was the unchanged pinned preview commit throughout.

| Check | Result |
| --- | --- |
| App commit | `3be904e7…`, as pinned |
| Permissions | Matched the reviewed policy: `ipc`, `network`, `wayland`, `fallback-x11`, `dri`, `input`, `xdg-run/xodus.sock:ro`; owns `io.xodus.ForzaSocial`; talks to `org.freedesktop.secrets` and `org.kde.secretservicecompat` |
| Flatpak overrides | None, user or system, global or app-specific |
| Shared libraries | `ldd -r` inside the sandbox found no missing library, undefined symbol or missing symbol version for `xodus-cli` or `xodus-overlay`. `xodus-forza` is the POSIX shell entry point |
| Runtime libraries resolved | `libwebkit2gtk-4.1.so.0.24.6`, `libgtk-4.so.1.2200.5` (GTK 4.22.5), `libadwaita-1.so.0`, `libSDL3.so.0.2.30`, plus GTK 3, libssl 3 and libdbus 1 |
| Secret Service from the sandbox | `NameHasOwner org.freedesktop.secrets` returned `true` |
| Overlay window | Rendered on Wayland with the "Forza Social" header, the empty friends/invitations state and the keyboard/controller hint row. It reported `Xodus service unavailable` and `Xodus service connection failed: No such file or directory (os error 2)`, which is expected because no native service is installed before Finish |
| Microsoft sign-in | The contributor ran `flatpak run io.github.volcmen.ForzaXodus login`. A KDE Wallet unlock prompt appeared; the Microsoft sign-in page rendered and the contributor completed the flow |
| Credential storage | Afterwards, Secret Service `SearchItems` with item labels read: `dev_license`, `device-tokens`, `user-DA` and `user-tokens` items for `Xodus Service` existed, all unlocked. No secret values were read |
| Console output | Only `Locale not supported by C library` warnings from GTK/GLib in the sandbox |

### Overlay shutdown observation

The overlay was started under a 12-second `timeout`. The timeout ended the
`flatpak run` command, but the sandboxed `xodus-overlay` process and its
`bwrap` parent kept the window open. A later `SIGTERM` did not end them;
`SIGKILL` did. Whether this behavior is new on the updated runtime was **not
compared** with the pinned runtime. Normal window closing was not tested.

## Limits

- One device, one runtime update and one sign-in. Token refresh, sign-in after a
  reboot, wallet cancellation and Gaming Mode sign-in were not tested.
- The overlay was never connected to a running native Xodus service, so friends,
  Invite and Join were not exercised.
- No composed Prepare or Finish transaction exists on this device. Doctor,
  storage tests and the runtime API checks were not run.
- No game launch, controller, Steam Input, microSD removal, suspend/resume or
  performance result is claimed.

## Proposed follow-up

For maintainer review: requalify the preview app against runtime commit
`ac43a2a40ddb855048f7d8e42c1cfd6ae2d0ad7d88b09939f5dc371a3735f464` and update
`tested_runtime_commit` if accepted. Consider how future Flathub updates within
branch 50 should be handled, since the Install guide's own app install performs
them. This record does not change the manifest.

Screenshots, console output and wallet item paths remain local. This record
publishes no account identifiers, tokens, wallet contents, licensed DLLs or
game files.
