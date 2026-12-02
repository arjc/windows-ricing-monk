# J&W Jibesh's Windows rice

### [GET STARTED](https://arjc.github.io/j-w/)

![Desktop setup](.public/riced.png)

My Windows desktop setup uses **GlazeWM** for window tiling, **YASB** for the
top bar, **THide** to hide the native taskbar, and **PecoFence** to organize
desktop files. This repository contains the GlazeWM configuration and a YASB
configuration/theme; it does not contain PecoFence or THide configuration
files.

> These configs change how your desktop behaves. Back up your existing
> configuration files before copying anything from this repository.

## What is in this repo

| Path | What it configures |
| --- | --- |
| [`GlazeWM/config.yaml`](GlazeWM/config.yaml) | GlazeWM workspaces, window rules, gaps, and keyboard shortcuts |
| [`YSAB/config.yaml`](YSAB/config.yaml) | YASB bar and widgets (the folder is currently named `YSAB`) |
| [`YSAB/styles.css`](YSAB/styles.css) | YASB bar/widget styling |
| [`YSAB/cc_icon_24.png`](YSAB/cc_icon_24.png) | Icon used by the YASB stylesheet |

PecoFence stores its settings in your Windows user profile, and THide is
controlled through its tray menu and CLI. Neither app has a config file in
this repository.

## Install the apps

Install the applications from their official sources. Install GlazeWM before
YASB so the bar's GlazeWM widgets can connect to it.

1. **[GlazeWM](https://github.com/glzr-io/glazewm/releases)** — download the
   latest release, or use `winget install GlazeWM`.
2. **[YASB](https://github.com/amnweb/yasb/releases)** — follow the
   [official installation guide](https://docs.yasb.dev/preview/installation).
   The official docs also list Winget, Scoop, and Chocolatey options.
3. **[PecoFence](https://github.com/DayuanJiang/PecoFence#get-pecofence)** —
   install from the [Microsoft Store](https://apps.microsoft.com/detail/9MV6WG3XNWSX?mode=direct),
   use `winget install DayuanJiang.PecoFence`, or choose an installer/portable
   build from the [official releases](https://github.com/DayuanJiang/PecoFence/releases).
4. **[THide](https://github.com/amnweb/thide/releases)** — the official
   [release page](https://github.com/amnweb/thide/releases) provides an MSI
   installer and portable ZIP. The MSI is simplest because it adds the CLI to
   PATH.

YASB's current documentation describes **YASB 3**. The checked-in
`YSAB/config.yaml` and `styles.css` use the older YASB configuration format;
the official docs warn that YASB 3 cannot read a YASB 2 config. Do not copy
these files into a YASB 3 setup as-is. Use a YASB version that supports this
format, or migrate the config to YASB 3 first.

## Install the GlazeWM config

GlazeWM's default config path is
`%USERPROFILE%\.glzr\glazewm\config.yaml`. From the repository root, run this
in PowerShell. It backs up an existing config before replacing it:

```powershell
$destination = Join-Path $env:USERPROFILE '.glzr\glazewm'
$config = Join-Path $destination 'config.yaml'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
if (Test-Path $config) {
    Copy-Item $config "$config.backup" -Force
}
Copy-Item '.\GlazeWM\config.yaml' $config -Force
```

Start GlazeWM from the Start menu or run `glazewm.exe start`. To have it start
when you sign in, right-click its system-tray icon and enable **Run on system
startup**. GlazeWM reloads this config with **Alt+Shift+R**.

## Install the YASB files

Only follow this section if you have a YASB version compatible with the
checked-in older-format config. YASB's config directory is normally
`%USERPROFILE%\.config\yasb`; confirm it with the version-specific YASB docs
or the app's **Open Config** menu item.

The repo's stylesheet starts with `@import "yasb_colors.css";`, but that file
is **not included** here. Find and copy the matching `yasb_colors.css` from
your original theme into the YASB config folder before relying on this
stylesheet, or adapt the stylesheet and its color variables yourself. The
included `cc_icon_24.png` must sit beside `styles.css`.

Back up existing files, then copy the supplied files from the repository root:

```powershell
$destination = Join-Path $env:USERPROFILE '.config\yasb'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
foreach ($name in @('config.yaml', 'styles.css', 'cc_icon_24.png')) {
    $target = Join-Path $destination $name
    if (Test-Path $target) {
        Copy-Item $target "$target.backup" -Force
    }
    Copy-Item ".\YSAB\$name" $target -Force
}
```

This config enables `watch_config` and `watch_stylesheet`, so compatible YASB
versions should pick up saved changes. The YAML connects to GlazeWM with
`glazewm.exe`; make sure GlazeWM is installed and available on PATH.

## Set up PecoFence

There is no PecoFence config file in this repo. Launch PecoFence from the
Start menu; its first run creates starter fences and sorts desktop icons.
Right-click a fence or the tray icon to create/rename fences and adjust
sorting rules. Use **Settings → Sorting rules** to decide where new desktop
files go; use **Apply now** to sort existing icons. Changes to a fence's
appearance, position, or sorting are saved by the app.

PecoFence keeps its user config at `%APPDATA%\PecoFence\config.json` (portable
mode uses a `config` folder next to the executable). Use its Settings or
official [manual](https://pecofence.jiang.jp/manual/) to change the layout;
do not expect a PecoFence config to be installed by copying this repo.

## Set up THide

THide has no config file here. Start it from the Start menu or run `thide
start`; it stays in the system tray. Use its tray menu or these commands:

```powershell
thide show
thide hide
thide toggle
thide stop
```

To start THide automatically when you sign in, run:

```powershell
thide enable-autostart
```

Undo that with `thide disable-autostart`. THide's CLI uses a per-user Windows
startup registry entry. The portable ZIP can run `.\thide.exe` from its
directory; the MSI adds `thide` to PATH.

## Startup order and coordination

First launch each app manually and make sure its config works. Then enable
sign-in startup:

- **YASB:** enable autostart from its setup/tray menu. Current YASB docs also
  document `yasbc enable-autostart`; use the command for the YASB version you
  installed.
- **GlazeWM:** either enable **Run on system startup** in its tray menu, or
  let this YASB config start it through its `glazewm.start_command`. Avoid
  enabling both startup routes unless you have checked how your versions
  handle a second start.
- **PecoFence:** its official installer enables **Start with Windows** by
  default. Change it in PecoFence Settings.
- **THide:** use `thide enable-autostart` after confirming you can restore the
  taskbar from its tray menu or `thide show`.

This setup combines a custom YASB bar with a hidden Windows taskbar. If the
bar or tray icons are hard to reach, disable THide autostart (`thide
disable-autostart`) and restore the taskbar (`thide show`) while troubleshooting.

## GlazeWM keyboard shortcuts

These are the main bindings in [`GlazeWM/config.yaml`](GlazeWM/config.yaml):

| Shortcut | Action |
| --- | --- |
| `Alt+H/J/K/L` or arrow keys | Focus a window in that direction |
| `Alt+Shift+H/J/K/L` or arrow keys | Move the focused window |
| `Alt+1` … `Alt+9` | Focus workspace 1–9 |
| `Alt+Shift+1` … `Alt+Shift+9` | Move the window to workspace 1–9 |
| `Alt+U/I/O/P` | Resize the focused window |
| `Alt+R` | Enter resize mode; use arrows or H/J/K/L |
| `Alt+D` | Toggle tiling direction |
| `Alt+C` | Cycle focus state |
| `Alt+Shift+Space` / `Alt+T` | Float / tile the focused window |
| `Alt+F` / `Alt+M` | Fullscreen / minimize the focused window |
| `Alt+V` | Open Windows Terminal |
| `Alt+Shift+R` | Reload GlazeWM config |
| `Alt+Shift+E` | Exit GlazeWM |

The [official GlazeWM documentation](https://github.com/glzr-io/glazewm#config-documentation)
explains config options and keybinding syntax.

## Official docs and troubleshooting

- [GlazeWM install, configuration, and FAQ](https://github.com/glzr-io/glazewm)
- [PecoFence install and feature guide](https://github.com/DayuanJiang/PecoFence)
  · [user manual](https://pecofence.jiang.jp/manual/)
- [THide install, CLI, and autostart instructions](https://github.com/amnweb/thide)
- [YASB installation](https://docs.yasb.dev/preview/installation)
  · [config folder and editing](https://docs.yasb.dev/preview/getting-started)
  · [configuration reference](https://docs.yasb.dev/preview/configuration)

If YASB fails to start or a bar/widget is missing, check its log and the
version mismatch first. If GlazeWM bindings do not respond, reload the config
and check that the tray app is running. If you need the native taskbar back,
run `thide show` or quit THide from its tray menu.
