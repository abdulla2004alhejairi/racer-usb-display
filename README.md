# racer-usb-display

A Linux driver for RACERTECH **"USB DISP"** screens (USB ID `34c7:2114`), such as the S700
portable dual-screen laptop extender and the S780pro triple-screen extender (sold as the FOQ 14"
Trip Quad Laptop Monitor Screen Extender). The vendor only ships Windows and macOS drivers. This one
was written from their protocol, reverse-engineered from those drivers (see
[docs/PROTOCOL.md](docs/PROTOCOL.md)).

Each screen plugged into the computer becomes a normal monitor. Arrange, rotate, mirror or extend
it in **Settings → Displays**, the same as any other screen.

> This is a fork of [tougenrip/racer-usb-display](https://github.com/tougenrip/racer-usb-display)
> that adds support for 1920x1200 panels (S780pro) and an Arch Linux package. See
> [Changes in this fork](#changes-in-this-fork).

## Tested hardware

| Model | Screens | Native mode | Desktop | Notes |
|---|---|---|---|---|
| S700 | 2 | 1920x1080 | GNOME 50, Ubuntu | upstream reference hardware |
| S780pro (FOQ 14" tri-screen) | 3 | 1920x1200 | KDE Plasma 6 Wayland, CachyOS | all three at native resolution, hotplug works |

All screens report the same USB ID. Check yours with `lsusb -d 34c7:2114`; one line per screen.

## How it works

- `racerd` runs as a root systemd service. For each screen that is plugged in, it creates an
  [evdi](https://github.com/DisplayLink/evdi) virtual monitor that reports the screen's own EDID
  (name, resolutions). The desktop renders into that monitor like a real one.
- Changed 32×8 tiles are JPEG-encoded on 8 cores and streamed over USB, the format the screen's
  firmware decodes. It handles the screen's two internal buffers, draws the mouse cursor, and
  power-cycles a screen that stops responding.
- Adaptive quality: the screen accepts about 18–20 MB/s, so big changes (window dragging, video)
  go out at lower JPEG quality for about 60 fps. Once motion stops, those areas are re-sent at full
  quality.
- Screens can be plugged and unplugged at any time.
- Brightness: the screens' firmware has a backlight setting (found in the Windows driver, not
  exposed by the vendor). Control it from a quick-settings slider or with `racerctl`.
- Night Light: evdi monitors have no gamma table, so GNOME can't tint them itself. A small user
  service (`racerd-nightlight`) reports GNOME's current colour temperature, and `racerd` applies
  the same warm tint to the picture before encoding.

## Install

Requirements: Ubuntu/Debian with `evdi-dkms` (DKMS signs the module for Secure Boot with your
MOK key).

```bash
sudo apt install evdi-dkms libevdi-dev libusb-1.0-0-dev libjpeg-turbo8-dev
make test
make deb
sudo apt install ./build/racer-usb-display_1.3.1_amd64.deb
```

The package enables and starts `racerd`, loads `evdi` (and at every boot), and installs a udev
rule so the diagnostic tools work without sudo. Remove it with
`sudo apt remove racer-usb-display`.

Without packaging: `make && sudo make install` (and `sudo make uninstall`).

### Arch Linux (and CachyOS, EndeavourOS, Manjaro)

Requirements: the evdi kernel module and libevdi, from the AUR package `evdi-dkms` (or
`evdi-dkms-git`), plus the kernel headers for your kernel (for example `linux-headers` or
`linux-cachyos-headers`). With Secure Boot on, the DKMS module must be signed with a key you
have enrolled.

```bash
sudo pacman -S --needed base-devel libusb libjpeg-turbo
# install evdi-dkms from the AUR with your helper, e.g.: paru -S evdi-dkms
cd packaging/arch
makepkg -f                      # builds and runs the encoder self-tests
sudo pacman -U racer-usb-display-*.pkg.tar.zst
sudo systemctl enable --now racerd
```

The screens then appear as `DVI-I-1`, `DVI-I-2`, ... in your display settings (KDE: **System
Settings → Display & Monitor**). Remove everything with `sudo pacman -Rns racer-usb-display`.

The GNOME extras are installed but stay off until you enable them:
`systemctl --user enable --now racerd-nightlight` and
`gnome-extensions enable racer-brightness@racer-usb-display`. On KDE, use `racerctl brightness`.

## Settings

`/etc/racerd.conf`:

| Setting | Default | |
|---|---|---|
| `quality` | 95 | JPEG quality for normal updates (the official drivers use 95) |
| `motion_quality` | 60 | JPEG quality while much of the screen changes. Lower is smoother, higher is sharper |
| `night_light` | 1 | follow GNOME's Night Light (`0` = never tint these screens) |
| `hub_reset` | 1 | power-cycle screens that are plugged in but stuck (see Troubleshooting) |
| `stats` | 0 | `1` logs frame rate, encode/USB times and data rate per screen every second |

Apply changes with `sudo systemctl restart racerd`.

## Brightness

The screens have a backlight setting in their firmware (0-100 %). The vendor never exposed it;
it was found in the Windows driver (see [docs/PROTOCOL.md](docs/PROTOCOL.md)). GNOME's own slider
only controls the laptop panel, so racer-usb-display adds its own:

- **Quick settings:** the "USB Screens" slider sets both screens; its menu (the arrow) has a
  slider per screen, labelled left/right by your layout. It comes with the package as the
  GNOME 50 extension `racer-brightness@racer-usb-display`. Turn it on once, then log out and
  back in (GNOME on Wayland only picks up newly installed extensions at login):

  ```bash
  gnome-extensions enable racer-brightness@racer-usb-display
  ```

- **Command line**, no sudo needed:

  ```bash
  racerctl brightness            # each screen's port, connector and brightness
  racerctl brightness 40         # all screens to 40 %
  racerctl brightness 1-11.1 70  # one screen
  racerctl reset                 # power-cycle screens that are connected but stuck
  ```

The physical buttons keep working, and both always show the screen's current value.

Both talk to `racerd` through `/run/racerd/control` (one text command per connection:
`list`, `set <port|all> <0-100>`, or `reset`). `racerd` also answers standard DDC/CI brightness
(VCP 0x10) on each screen's I2C bus, so tools that send DDC/CI directly work too. `ddcutil` (and
desktops built on it, such as KDE) currently won't: it rejects evdi's I2C buses during its own
detection, before any DDC/CI is sent.

## Troubleshooting

```bash
systemctl status racerd
journalctl -u racerd -f          # live log: screens connecting, powering on/off, errors
lsusb -d 34c7:2114               # are the screens seen on USB?
python3 tools/probe.py           # read status and EDID from each screen (read-only)
```

- **Screen detected but black:** check that it is enabled in Settings → Displays and save the
  layout once (Apply, then Keep Changes). Without a saved layout, GNOME may leave new screens off
  after they reconnect.
- **A screen stays dark after a restart or replug until you move the mouse onto it:** evdi
  tells racerd a screen's mode only at the desktop's next frame for that screen, and GNOME
  doesn't redraw a screen where nothing changed. The bundled GNOME extension (see Brightness)
  notices a screen in this state and makes GNOME redraw, so it comes on within a few seconds.
  `racerctl brightness` shows such a screen as `waiting`.
- **Two screens swapped places:** the screens report identical EDIDs, so the desktop tells them
  apart only by connector name (`DVI-I-1`, `DVI-I-2`). `racerd` keeps each USB port on the same
  evdi device, recorded in `/var/lib/racerd/ports` (`<usb port> evdi.N` per line). To swap them
  for good, swap the two device names in that file and `sudo systemctl restart racerd`.
- **Screens stay off after the monitor was on its power-only cable (e.g. overnight):** the
  screen controllers can get stuck while powered with no computer attached. The kernel log
  (`journalctl -k`) shows `device descriptor read/all, error -71` and `unable to enumerate USB
  device` for ports of the monitor's internal hub (`1a40:0101`), and replugging the data cable
  doesn't help because the power cable keeps them powered. `racerd` notices a hub port that has a
  device connected but not enumerated for 20 s and power-cycles that port (at most twice), so the
  screens come up on their own about half a minute after connecting. `racerctl reset` does it
  immediately. Ports that are empty or have a working device are never touched; set
  `hub_reset = 0` to turn the automatic reset off.
- **`no evdi device available`:** the evdi module is not loaded: `sudo modprobe evdi`. On Secure
  Boot systems the DKMS module must be signed with an enrolled MOK key.
- **Night Light not applied:** `systemctl --user status racerd-nightlight` (it starts with
  each graphical login; right after installing, log out and back in once, or run
  `systemctl --user start racerd-nightlight`). `cat $XDG_RUNTIME_DIR/racerd-nightlight` shows
  the temperature racerd is told (6500 = off).
- Running `racerd` by hand for debugging: `sudo systemctl stop racerd && sudo build/racerd -v`.

## Layout

| Path | |
|---|---|
| `src/racerd.c` | the service: USB hotplug, evdi monitors, cursor, frame pacing, recovery |
| `src/racer_enc.c` | parallel tile encoder: double-buffer tracking, adaptive quality |
| `tools/` | `probe.py` (read-only check), `send_test.py` (colour bars), `racer_encoder.py` (reference encoder in Python) |
| `tests/` | `make test`: encoder self-checks, tiles decoded with libjpeg |
| `data/`, `packaging/` | systemd unit, udev rule, config, `.deb` metadata |
| `docs/PROTOCOL.md` | the USB protocol and everything learned about the screen |

## Changes in this fork

- **1920x1200 panels.** `racerd` used to give evdi a fixed 1920x1080 pixel limit, so the
  S780pro's native 1920x1200 mode was dropped. The limit now comes from the largest detailed
  timing in each screen's EDID (falling back to 1920x1080).
- **Arch Linux package** in `packaging/arch/` (PKGBUILD with the encoder self-tests in `check()`).
- **Stuck-screen recovery.** `racerd` power-cycles hub ports whose screen is connected but fails
  to enumerate (after the monitor sat on its power-only cable), plus `racerctl reset`.
- **udev rule** no longer names the Debian-only `plugdev` group; access comes from the
  `uaccess` tag, which works on any systemd distribution.

## License

MIT, see [LICENSE](LICENSE). Not affiliated with Racer Tech; "RACERTECH" is used only to name the
hardware this driver supports.
