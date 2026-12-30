---
title: Running Morrowind on a Raspberry Pi 5 with OpenMW
date: 2026-12-29 21:30:00
tags:
    - raspberry-pi
    - linux
    - retro
    - games
    - morrowind
    - openmw
---

I wanted to put together a computer for my kids using hardware I already had. I considered a few old desktops, but ultimately settled on a Raspberry Pi 5 with 4 GB of RAM and a 32 GB microSD card. I wanted it to be a computer they could play games on, experiment with, and learn a little about Linux, without giving them unrestricted access to the web.

One of the games I most wanted to introduce my son to was The Elder Scrolls III: Morrowind. He is nine, and I was only a little older than he is now when I played the game shortly after it came out in 2002. Back then I played it on an early Athlon XP with a GeForce4 Ti 4200 and, if I remember correctly, around 1 GB of RAM.

Morrowind has held up remarkably well. It's a single-player game that can be played completely offline, and I love the idea of letting him discover the same world that I explored when I was younger.

Rather than trying to run the original Windows executable on an ARM processor, I used [OpenMW](https://openmw.org/), an open-source reimplementation of the Morrowind engine. It runs natively on ARM64 and uses the original game data.

I eventually got it running at a steady 30 FPS outdoors at 1920×1200, with the viewing distance slider set to maximum. Getting there required working through a graphics acceleration problem that initially made the Pi look much slower than it actually was.

## The fix, if you already have OpenMW installed

For anyone in a hurry, this is the command that resolved the software-rendering problem on my Pi:

```bash
flatpak run --socket=x11 --nosocket=wayland \
  --env=SDL_VIDEODRIVER=x11 org.openmw.OpenMW
```

The important part was explicitly forcing SDL onto X11 (through XWayland on my desktop). That changed the renderer in the OpenMW log from LLVMpipe to V3D. Below is the complete setup, including how to make the fix permanent and create a desktop shortcut.

## My hardware and software configuration

| Component | Configuration |
| --- | --- |
| Raspberry Pi | Pi 5, 4 GB RAM |
| Storage | 32 GB microSD |
| Operating system | 64-bit Raspberry Pi OS, Debian 13 / Trixie generation |
| Desktop | Wayland with XWayland available |
| GPU | Broadcom VideoCore VII |
| Mesa | 26.2.8, Raspberry Pi OS build |
| OpenMW | 0.51.0, ARM64 Flatpak |
| Display | 1920×1200 |

These version numbers describe the setup I tested, rather than minimum requirements. The graphics driver and Flatpak runtime may change in later releases.

## Step 1: Install OpenMW

On my Raspberry Pi OS installation, the native OpenMW package was not available in the configured APT repositories. You can check yours first:

```bash
apt-cache policy openmw openmw-launcher
```

Rather than mixing Debian releases to obtain a native package, I installed the ARM64 Flatpak from Flathub:

```bash
sudo apt update
sudo apt install -y flatpak mesa-utils

flatpak remote-add --if-not-exists flathub \
  https://flathub.org/repo/flathub.flatpakrepo

flatpak install flathub org.openmw.OpenMW
```

Start the launcher:

```bash
flatpak run org.openmw.OpenMW
```

## Step 2: Install the original game data

OpenMW supplies the engine, not the commercial game assets. I used a backup of my original Morrowind disc. You can also use the data from another legitimate copy of the game.

Use OpenMW's installation wizard or point the launcher at the existing `Data Files` directory. At a minimum, the original game needs `Morrowind.esm`, `Morrowind.bsa` and the associated assets. Tribunal and Bloodmoon are optional if you only want to play the base game.

Under **Data Files** in the launcher:

- Add the directory containing the original game assets.
- Enable `Morrowind.esm` under Content Files.
- Ensure `Morrowind.bsa` is enabled under Archive Files.
- If you have the expansions, register their corresponding data files and archives as well.

One problem I ran into early on was a purple background and an error about a missing `meshes/base_anim.nif` resource. This was an asset-loading problem, not the GPU problem described below. It is worth checking that the archive is actually enabled and that the engine can access it.

For the Flatpak, the configuration and log files were located here:

```bash
cd ~/.var/app/org.openmw.OpenMW/config/openmw

grep -E '^(data|fallback-archive|content)=' openmw.cfg
```

With just the original game, expect entries along these lines (with your own real data path):

```ini
data="/path/to/Morrowind/Data Files"
fallback-archive=Morrowind.bsa
content=Morrowind.esm
```

Avoid replacing the entire configuration file with this example; the launcher generates other settings that should be preserved.

## Step 3: Install the optimization mods (optional)

Two mods are particularly well suited to a low-power machine:

- [Morrowind Optimization Patch (MOP)](https://www.nexusmods.com/morrowind/mods/45384), which optimizes many of the original models.
- [Project Atlas](https://www.nexusmods.com/morrowind/mods/45399), which uses atlased textures and replacement meshes to reduce unnecessary draw calls.

Neither is a high-resolution texture overhaul. The idea is to render essentially the same game more efficiently.

I downloaded both archives on another computer and transferred them to the Pi. Assuming they are named `mop.7z` and `atlas.7z` and are in the current directory:

```bash
sudo apt install -y 7zip

mkdir -p ~/OpenMWMods/{MOP,ProjectAtlas}

7z x mop.7z -o"$HOME/OpenMWMods/MOP"
7z x atlas.7z -o"$HOME/OpenMWMods/ProjectAtlas"
```

Give the Flatpak read-only access to the mod directories:

```bash
flatpak override --user \
  --filesystem="$HOME/OpenMWMods:ro" \
  org.openmw.OpenMW
```

In the launcher, open **Data Files → Data Directories** and append the following directories in order, after the original game data:

```text
~/OpenMWMods/MOP/00 Core
~/OpenMWMods/ProjectAtlas/00 Core
~/OpenMWMods/ProjectAtlas/01 Textures - Vanilla
```

Use the actual full paths when adding them. Check your extracted archives, since folder names can change between mod versions.

Project Atlas goes after MOP so that the atlas meshes take precedence. I selected the vanilla texture option and skipped the optional higher-resolution assets and compatibility patches. These components are mesh and texture replacements, so no additional ESP plugins are necessary.

The launcher can display Flatpak document-portal paths rather than the original paths. To confirm that the directories are registered by the engine, launch the game once and inspect the log:

```bash
grep -Ei '00 Core|Textures - Vanilla' \
  ~/.var/app/org.openmw.OpenMW/config/openmw/openmw.log
```

I confirmed that all three mod directories were loaded. I did not independently benchmark their individual gains, so I am not attributing the eventual threefold FPS improvement to the mods.

## Step 4: Check the actual renderer

At first, I was getting about 10 FPS outdoors, even after reducing the graphics settings. I initially assumed that the Pi simply wasn't fast enough. That turned out to be the wrong assumption.

OpenMW's log can tell you exactly which OpenGL renderer the application is using:

```bash
grep -iE 'renderer|vendor|OpenGL' \
  ~/.var/app/org.openmw.OpenMW/config/openmw/openmw.log
```

My initial result included:

```text
OpenGL Renderer: llvmpipe (LLVM 21.1.8, 128 bits)
```

LLVMpipe is Mesa's software renderer. Instead of using the Pi's GPU, the CPU was rendering the graphics as well as executing the game logic.

Meanwhile, a check outside the Flatpak:

```bash
glxinfo -B
```

showed that Raspberry Pi OS itself was successfully using V3D. The GPU was working; OpenMW simply wasn't using it.

I also checked the Flatpak permissions, the bundled Mesa runtime and the presence of the V3D driver and `/dev/dri` devices inside the sandbox. They were all present. The problem was specific to the graphics initialization path.

## Step 5: Force SDL to use X11

This is the command that finally worked:

```bash
flatpak run --socket=x11 --nosocket=wayland \
  --env=SDL_VIDEODRIVER=x11 org.openmw.OpenMW
```

The explicit SDL environment variable matters. Earlier experiments that only changed the Flatpak's display sockets had not resolved the problem.

On my Wayland desktop, this allowed OpenMW to run through XWayland using the hardware-accelerated X11 graphics path. After launching the game again, the log reported:

```text
OpenGL Renderer: V3D 7.1.7.0
```

That was the breakthrough. Outdoor frame rates immediately reached 30 FPS, including at the monitor's native 1920×1200 resolution. I subsequently moved the viewing distance slider all the way up and was still holding 30 FPS in the areas I tested.

The FPS cap means these observations establish a playable 30 FPS, not the maximum the GPU can deliver. I did not benchmark every large city or expansion area.

To make the fix persistent for this application only, close the game and run:

```bash
flatpak override --user \
  --socket=x11 --nosocket=wayland \
  --env=SDL_VIDEODRIVER=x11 org.openmw.OpenMW
```

Now the regular launcher command works:

```bash
flatpak run org.openmw.OpenMW
```

Verify the renderer in the log again after a normal launch and after rebooting.

## Step 6: Graphics settings and a desktop shortcut

I would start with antialiasing, shadows, distant terrain, expensive water effects and post-processing disabled. Once you know the GPU is being used, increase resolution and viewing distance until you find a comfortable balance. Press F3 in-game to cycle through the performance displays.

I want my kids to be able to use the computer without having to remember terminal commands or navigate an engine configuration utility. Once the game is set up, create a shortcut that launches Morrowind directly, bypassing the launcher:

```bash
mkdir -p ~/Desktop
cat > ~/Desktop/Morrowind.desktop <<'DESKTOP'
[Desktop Entry]
Name=Morrowind
Exec=flatpak run --command=openmw org.openmw.OpenMW
Icon=org.openmw.OpenMW
Terminal=false
Type=Application
Categories=Game;
DESKTOP

chmod +x ~/Desktop/Morrowind.desktop
```

The application-specific Flatpak override applies to this shortcut too. Double-click **Morrowind** on the desktop and choose to execute the launcher if the desktop asks. Use the ordinary OpenMW launcher from the applications menu or terminal when you need to change settings or mods.

I also recommend testing from whichever Linux account will actually be playing: the Flatpak override, configuration and saves in this setup are per-user. For a machine used by children, a separate non-administrator account is useful if you want to prevent casual installation of a web browser. Morrowind itself does not need internet access to play once installed.

## The result

| Before the fix | After the fix |
| --- | --- |
| LLVMpipe software renderer | Confirmed V3D hardware renderer |
| Approximately 10 FPS outdoors | Held at 30 FPS in the outdoor areas I tested |
| Graphics settings reduced in an attempt to improve performance | Native 1920×1200 resolution and maximum viewing distance |

This was not a controlled benchmark at identical settings. The final game was capped at 30 FPS, and I haven't tested every location. Still, it is a much better experience than what I had before. Even temporarily underclocking the Pi while waiting for better cooling didn't make Morrowind appreciably less playable in my subsequent testing.

It's funny to think that a game which originally needed a full desktop PC with a dedicated graphics card can now run on a little board sitting on my son's desk. More importantly, he can launch it himself just like any other game.

## Other articles in this series

- [Running EarthSiege 2 on a Raspberry Pi 5 with HERCULAN](/2026/12/29/Running-EarthSiege-2-on-a-Raspberry-Pi-5-with-HERCULAN/)
- [Diagnosing GPU acceleration problems on a Raspberry Pi](/2026/12/29/Diagnosing-GPU-acceleration-problems-on-a-Raspberry-Pi/)

## References

- [OpenMW project and downloads](https://openmw.org/)
- [OpenMW configuration and save file locations](https://openmw.readthedocs.io/en/stable/reference/modding/paths.html)
- [Flatpak command reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html)
- [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
- [Morrowind Optimization Patch](https://www.nexusmods.com/morrowind/mods/45384)
- [Project Atlas](https://www.nexusmods.com/morrowind/mods/45399)
