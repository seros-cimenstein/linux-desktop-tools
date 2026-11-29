<div align="center">

<img src="docs/logo.svg" width="84" alt="Desktop monitor with a command prompt">

# linux-desktop-tools

**Pick a small fix for your Linux desktop. Install only what you need.**

Six independent tools for input, screen locking, fan noise, and USB drive encryption.
I wrote them for a ThinkPad T480 running Sway on CachyOS and a second laptop running
Cinnamon on X11.

![Linux](https://img.shields.io/badge/platform-Linux-36465a?logo=linux&logoColor=white) ![C](https://img.shields.io/badge/language-C-375a7f?logo=c&logoColor=white) ![Python 3](https://img.shields.io/badge/Python-3-3776ab?logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/shell-Bash-3f7354?logo=gnubash&logoColor=white) ![MIT](https://img.shields.io/badge/license-MIT-7c9cff)

<img src="docs/screenshots/pen-test.png" width="820" alt="Pen test page marking a break in red and hitches in amber">

<sub>The pen test page shows an example drawn with automated mouse input, not stylus measurements or a before-and-after result.</sub>

</div>

---

## Pick a tool

| If you want to… | Start here | Language |
|---|---|---|
| Jump, glide, and click with the keyboard on Sway or X11 | [vim_mouse](#vim_mouse) | C |
| Lock to a black screen and enter your password without a prompt | [dark_screenlock](#dark_screenlock) | C |
| Smooth short dropouts when using an active stylus on a finger-only touchscreen | [touch-gap-bridge](#touch-gap-bridge) | Python |
| Trade CPU speed for less fan noise on one or several Linux hosts | [quietmode](#quietmode) | Bash |
| Stop roughly one-second Sway input freezes, or measure them | [stutter_fix](#stutter_fix) | Bash, Python |
| Encrypt a USB drive with LUKS2 and unlock it automatically afterward | [usb-luks](#usb-luks) | Bash |

## How it works

```mermaid
flowchart LR
  you(("You<br/>one desktop problem<br/>pick a tool"))
  input(("Input tools<br/>pointer and stylus<br/>route input"))
  you -->|"move or draw"| input
  lock(("Screen locker<br/>Wayland or X11<br/>blanks displays"))
  you -->|"lock session"| lock
  power(("quietmode<br/>CPU and power<br/>applies caps"))
  you -->|"cap CPU speed"| power
  sway(("stutter_fix<br/>Sway scheduling<br/>stops realtime mode"))
  you -->|"apply scheduling fix"| sway
  disk(("usb-luks<br/>USB drives<br/>prompts for encryption"))
  you -->|"plug in drive"| disk
  disk -.->|"encryption prompt"| you
```

## Quick start

Each folder is a separate tool with its own README and installation steps. None depends
on the others.

```sh
git clone https://github.com/seros-cimenstein/linux-desktop-tools.git
cd linux-desktop-tools
```

Start each recipe below from the root of the clone. Read [Safety and status](#safety-and-status)
before using an installer.

### vim_mouse

Jump the pointer with a two-letter grid (`wl-kbptr` on Sway, `x11-kbptr` on X11).
Then use `vim-mouse` to glide, click, or drag from the keyboard.

**Needs:** a C compiler and Make. For Sway, use the Wayland development libraries and
protocols, `wayland-scanner`, `libxkbcommon`, Cairo, `pkg-config`, Git, Meson, and Ninja.
On X11, use the X11, Xtst, Xext, and Cairo headers and runtime libraries. On Debian,
Ubuntu, or Mint, the installer can download missing headers into `~/.local`.

```sh
cd vim_mouse
./install.sh
```

On Sway, add the printed bindings to the Sway config and run `swaymsg reload`. On Cinnamon,
the installer adds `Super+g` and `Super+c`; other X11 desktops get commands to bind
manually. Use `$mod+g` for the grid and `$mod+c` for glide mode (`h j k l` or arrows,
`Space` to click or drag, `Return` to right-click, `Esc` to stop). Both commands install
under `~/.local` without sudo. See the [vim_mouse guide](vim_mouse/README.md) for the full
key table, backend selection, speed flags, and uninstall.

### dark_screenlock

Pitch-black Wayland or X11 screen locker with no visible password field. Password entry
uses PAM and is ignored until you arm it with `Ctrl+Alt+P`.

**Needs:** Make, a C compiler, `pkg-config`, and PAM headers. Wayland needs a compositor
that supports `ext-session-lock-v1` (such as Sway or Hyprland), plus `wayland-client`,
`xkbcommon`, `wayland-protocols`, and `wayland-scanner`. The X11 build needs `libX11`.

```sh
cd dark_screenlock
make install                 # Wayland; installs to ~/.local/bin
# On X11, use: make BACKEND=x11 install
~/.local/bin/dark-screenlock
```

Press `Ctrl+Alt+P` to arm it, type your password, then press Enter. If you get it wrong,
arm it again. A crash releases the lock on X11. See the [dark_screenlock guide](dark_screenlock/README.md)
for other keys, background mode, and uninstall.

### touch-gap-bridge

Bridges short lift-offs and smooths freezes from an active stylus on a finger-only
touchscreen. It grabs the real touchscreen and sends the adjusted input through a virtual
copy.

**Needs:** Linux with uinput, Python 3, [python-evdev](https://pypi.org/project/evdev/),
read access to the touchscreen event device, and write access to `/dev/uinput`. The
provided systemd unit runs as root.

```sh
cd touch-gap-bridge
sudo ./touch-gap-bridge                              # Raydium defaults
# Other panels: sudo ./touch-gap-bridge --match "<panel name>" --verbose
```

To run it at boot, use the [systemd setup](touch-gap-bridge/README.md#usage) in the tool
guide. The default device match, gap, distance, and smoothing are tuned for one panel;
check the guide before using another one.

**Pen test page:** Open the local [pen-test.html](touch-gap-bridge/pen-test.html) file
directly in a browser and draw. It needs no installation, shows breaks and hitches, and
works independently of the bridge. The optional HTTP logging server is not included.

### quietmode

Caps CPU frequency and, on Intel systems with writable RAPL controls, package power.
Turn it on or off locally or on several hosts over SSH.

**Needs:** Bash, sudo, systemd for the installer and persistence, and writable Linux
CPU frequency or power controls. Remote use needs SSH access to hosts where quietmode
is installed. Power Profiles Daemon is used if available.

```sh
cd quietmode
# Copy and tune a sample from conf/ as conf/<hostname>.conf first.
./install.sh
quietmode on
quietmode status
quietmode off
```

Run the installer from your regular account. It adds a sudoers rule for passwordless
`quietmode on` and `quietmode off`. `./deploy.sh laptop` copies and installs it over SSH;
use `quietmode on laptop` for one remote or `quietmode on all` for local plus
configured peers. See the [quietmode guide](quietmode/README.md) for caps, config, and removal.

### stutter_fix

Fixes roughly one-second Sway input freezes and repeated letters caused by Sway running
with realtime scheduling on the documented setup.

**Needs:** Sway on a Pacman-based setup like CachyOS, sudo, the capability tools
`setcap` and `getcap`, and `prlimit` and `chrt`. The wrapper relies on `/usr/local/bin`
being ahead of `/usr/bin` in `PATH`; the startup guard covers launches that bypass it
if the Sway config includes `/etc/sway/config.d/`.

```sh
cd stutter_fix
./install.sh  # requests sudo; updates the running Sway without logout
chrt --pid "$(pidof sway)"
```

The scheduling policy should be `SCHED_OTHER`. The installer adds a Pacman hook, changes
Sway startup and live scheduling, and can be reversed with `./install.sh uninstall`
(takes effect on the next Sway start). See the
[diagnosis and measured results](stutter_fix/README.md#evidence) from the original ThinkPad.

**Diagnostic tools:** From `stutter_fix/`, with Sway running and Python 3 installed:

- `python3 tools/sway-stall-capture.py 180` measures stalls over a 180-second sample without
  root. It reports CPU time, IPC latency, GPU interrupts, and other activity around each stall.
- `sudo python3 tools/sway-freeze-stack.py` uses SysRq-L and the kernel journal to collect a
  CPU backtrace on a stall. It needs root and a kernel with SysRq support; it does not change
  Sway's scheduling.

### usb-luks

Prompts when a USB drive is plugged in. It offers LUKS2 encryption while keeping the files
on supported filesystems, and can unlock and mount drives it encrypted on this PC.

**Back up the drive first.** Encryption rewrites or recreates the partition; an error,
power cut, or unplug could lose data.

**Needs:** systemd, udev, udisks2, a graphical session, and root for installation. The
installer checks for `cryptsetup`, `udisksctl`, `zenity`, `notify-send`, `rsync`, `sfdisk`,
`wipefs`, `resize2fs`, `e2fsck`, `dumpe2fs`, `mkfs.ext4`, `runuser`, and `flock`. Btrfs
drives also need `btrfs-progs`.

```sh
cd usb-luks
sudo ./install.sh
```

Plug in the backed-up drive to get the prompt. To see whether a particular partition
would be offered, run `usb-luks check sdX1`, replacing `sdX1` with the actual device name.
See the [usb-luks guide](usb-luks/README.md) for filesystem-specific methods, staging
space, headless use, the loop-device self-test, and uninstall. Drives restored from a
staged copy use ext4 and no longer open on Windows or macOS.

## Safety and status

These are personal tools, tested only on the machines described in each README. Several of
them install system files, sudoers rules, udev rules or systemd units, or run as root; read
the installer before running it.

- `dark_screenlock` and `usb-luks` deal with security but have **not been security-audited**.
- `usb-luks` **re-encrypts drives**. Back up a drive before letting it encrypt it.

## License

MIT, see [LICENSE](LICENSE).
