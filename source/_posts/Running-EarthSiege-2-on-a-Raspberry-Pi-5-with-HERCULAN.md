---
title: Running EarthSiege 2 on a Raspberry Pi 5 with HERCULAN
date: 2026-12-29 22:15:00
tags:
    - raspberry-pi
    - linux
    - retro
    - games
    - earthsiege
    - herculan
---

After getting Morrowind running on a Raspberry Pi 5 for my kids, I wanted to see what other classic PC games I could bring back to life. I have fond memories of the old MechWarrior-style games, particularly EarthSiege 2. There was something especially fun about piloting a HERC, customizing its equipment, and tackling missions in a machine you had configured yourself.

My son is nine and we regularly work on projects involving computers, electronics, and mechanical things together. I thought a classic mech simulator would be a fun addition to his little gaming computer, especially if we could eventually use an old Microsoft SideWinder joystick I still have. The joystick is a separate project; I haven't tested it with this setup yet.

I found [HERCULAN](https://github.com/kevinfoley/Herculan), a modern, open-source reimplementation of the EarthSiege engine written in C#/.NET. It supports the use of original EarthSiege 2 game data. Its Linux release was built for x86-64 when I tried it, but the source could be compiled natively for ARM64.

Getting the engine to run on the Raspberry Pi involved two distinct problems: building a missing native ARM64 library and getting the graphics context to use the GPU instead of the CPU. This is the process that got both working on my system, without modifying HERCULAN's source code.

## The fix, if you already have HERCULAN installed

With the ARM64 cimgui library installed, this was the combination that finally got EarthSiege 2 running smoothly on the Raspberry Pi's own monitor:

```bash
cd ~/Games/EarthSiege2/Engine

MESA_GL_VERSION_OVERRIDE=3.3 \
MESA_GLSL_VERSION_OVERRIDE=330 \
./Herculan
```

This is an experimental compatibility workaround. It changes the OpenGL and GLSL versions reported by Mesa; it does not add features that the GPU or driver lacks. It is best scoped to this one game.

## My hardware and software configuration

| Component | Configuration |
| --- | --- |
| Raspberry Pi | Pi 5, 4 GB RAM |
| Storage | 32 GB microSD |
| Operating system | 64-bit Raspberry Pi OS, Debian 13 / Trixie generation |
| Desktop | Wayland with XWayland available |
| GPU | Broadcom VideoCore VII |
| Mesa | 26.2.8, Raspberry Pi OS build |
| Native OpenGL | 3.1, as reported by eglinfo |
| Native GLSL | 1.40 |
| Native OpenGL ES | 3.1 |
| HERCULAN | Upstream source checkout published for linux-arm64 using .NET 8 |
| Display | 1920×1200 |

I did not record the exact HERCULAN Git commit, so the instructions reflect the repository layout and dependency versions I used in December 2026. The later experiments were performed on a temporarily underclocked Pi while waiting for cooling and power supply upgrades. I did not record a numerical FPS benchmark for EarthSiege 2.

## Step 1: Obtain the game data

HERCULAN can install EarthSiege 2 directly from a compatible CD or ISO image. Its project documentation links to information about the publisher's freeware release, as well as supported retail editions. Obtain the game data from an authorized source; the engine repository alone is not a complete copy of the game.

I kept the ISO and source code under `~/Games/EarthSiege2`.

## Step 2: Install the build dependencies and .NET SDK

The following packages were part of my setup:

```bash
sudo apt update
sudo apt install -y git curl wget build-essential cmake \
  libgl1 libegl1 libopenal1 libsdl2-2.0-0 \
  mesa-utils zlib1g
```

These are not necessarily the complete dependency list for every installation. Package names and native runtime dependencies vary by distribution. Consult the [HERCULAN project](https://github.com/kevinfoley/Herculan) and [.NET dependency documentation](https://learn.microsoft.com/en-us/dotnet/core/install/linux) if you are starting from a minimal OS image.

Install the ARM64 .NET 8 SDK using Microsoft's [official installation script](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual):

```bash
curl -fsSL https://dot.net/v1/dotnet-install.sh \
  -o /tmp/dotnet-install.sh

bash /tmp/dotnet-install.sh --channel 8.0 --architecture arm64

export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$DOTNET_ROOT:$PATH"

dotnet --info
```

The SDK should report an ARM64 architecture. If you want it available in future shell sessions, add the two export lines to your shell profile.

## Step 3: Compile HERCULAN for ARM64

```bash
mkdir -p ~/Games/EarthSiege2
cd ~/Games/EarthSiege2

git clone https://github.com/kevinfoley/Herculan.git
cd Herculan/Herculan

dotnet publish src/Herculan.Engine.Host \
  -c Release \
  -r linux-arm64 \
  --self-contained true \
  -o "$HOME/Games/EarthSiege2/Engine"
```

The self-contained publish produces an executable with its .NET runtime. Check the result:

```bash
cd ~/Games/EarthSiege2/Engine
file Herculan
```

The file should be an ARM aarch64 ELF executable. At this point my build succeeded, but the application did not run correctly yet.

If reproducing this with a future checkout, record `git rev-parse HEAD` and `dotnet --info` so that the exact build environment can be reproduced. The upstream project may change its target framework, dependency versions or project layout.

## Step 4: Build the missing native cimgui library

After some initial graphics initialization crashes, I was able to get far enough to see the following error:

```text
Unable to load shared library 'cimgui'
```

The problem was that the ImGui.NET dependency contained an x86-64 Linux native library but no compatible ARM64 library for my publish target. Compiling the C# application for ARM64 did not automatically compile its native dependencies.

I checked the versions with:

```bash
cd ~/Games/EarthSiege2/Herculan/Herculan

dotnet list src/Herculan.Engine.Host package --include-transitive \
  | grep -i imgui
```

My checkout used ImGui.NET **1.90.8.1** and Silk.NET.OpenGL.Extensions.ImGui **2.23.0**. Match the native library to your managed ImGui bindings; do not blindly use the newest cimgui release.

For that combination, I used the [ImGui.NET native build repository, tag v1.90.8](https://github.com/ImGuiNET/ImGui.NET-nativebuild/tree/v1.90.8):

```bash
cd ~/Games/EarthSiege2

git clone --recursive --branch v1.90.8 \
  https://github.com/ImGuiNET/ImGui.NET-nativebuild.git

cd ImGui.NET-nativebuild
bash build-native.sh release
```

The actual build script is `build-native.sh`. I originally used a debug build to troubleshoot the engine and later built and successfully substituted the Release version. The Release build did not make a noticeable difference to gameplay performance, but is the sensible choice for normal use.

If CMake fails with a missing `libjsoncpp.so.26` on the same Trixie-based setup, I resolved that dependency problem by reinstalling CMake and `libjsoncpp26`:

```bash
sudo apt update
sudo apt install --reinstall cmake libjsoncpp26
cmake --version
```

Check package availability on your release first; don't symlink an unrelated library version to satisfy the loader. Re-run the Release build after repairing CMake.

Locate and verify the ARM64 shared library:

```bash
find . -name '*cimgui*.so'

file cimgui/build/Release/cimgui.so
ldd cimgui/build/Release/cimgui.so
```

The architecture must be aarch64 and all required libraries must be found. With HERCULAN closed, install it beside the executable, named as expected by .NET's native library loader:

```bash
cp cimgui/build/Release/cimgui.so \
  "$HOME/Games/EarthSiege2/Engine/libcimgui.so"
```

This is the ARM64 library missing from the original publish. The engine does not need to be rebuilt just to install it.

## Step 5: The GPU compatibility fix

My initial rendering workaround involved Zink, which translates OpenGL into Vulkan. The game became playable enough to install the data and load a mission, but gameplay was still slow.

The clue was looking at the running process, rather than trusting a generic graphics utility:

```bash
top -H -p "$(pgrep -n -x Herculan)"
```

The four heavily utilized threads named `llvmpipe-0` through `llvmpipe-3` strongly suggested that the CPU was still doing rendering work. Rebuilding ImGui in Release mode hadn't solved this, and underclocking the Pi made the game significantly slower.

I inspected the HERCULAN source to see what graphics API it was expecting:

```bash
cd ~/Games/EarthSiege2/Herculan

grep -RInE 'GLFW|GraphicsAPI|ContextAPI|ContextProfile|APIVersion' \
  --include='*.cs' .

grep -RIn '#version' --include='*.glsl' .
```

Two things stood out:

1. The engine uses GLFW through Silk.NET for its windows and graphics contexts. Unlike OpenMW, changing `SDL_VIDEODRIVER` is not a reliable way to change its window backend.
2. The game shaders declare `#version 330 core`, and the project requires OpenGL 3.3.

Meanwhile, `eglinfo -B` on my Pi reported desktop OpenGL 3.1 and GLSL 1.40 for the V3D renderer. LLVMpipe could advertise OpenGL 4.6.

I tried persuading Mesa to expose the context and shader versions the engine expected, **without forcing any particular graphics driver**:

```bash
cd ~/Games/EarthSiege2/Engine

MESA_GL_VERSION_OVERRIDE=3.3 \
MESA_GLSL_VERSION_OVERRIDE=330 \
./Herculan
```

This worked. The game launched, I could play a mission, and the GPU utilization monitor showed substantial activity while CPU utilization was comparatively low. Gameplay was visibly smoother.

If starting from a fresh setup, this is the command I would try immediately after installing the ARM64 cimgui library. Use the engine's installer to select your EarthSiege 2 ISO or existing compatible game directory.

**A qualification:** I observed GPU activity and smooth local gameplay rather than recording the GL renderer string from inside HERCULAN's actual context or measuring its FPS. This is strong evidence that we got off the software-rendering path, but not a formal performance benchmark or proof of complete OpenGL 3.3 compatibility.

The [Mesa documentation](https://docs.mesa3d.org/envvars.html) explicitly cautions that these version overrides may advertise capabilities which the driver does not really implement. They do not magically upgrade the GPU. This workaround may cause glitches or crashes in other games, or even in parts of HERCULAN that I have not tested. I would keep it scoped to this application, not set it globally.

## Step 6: Install and play the game

If you're setting up a fresh copy, launch the engine with the working environment variables in Step 5 from a terminal inside your graphical desktop.

In HERCULAN's game selection or installation interface, choose EarthSiege 2 and either point the engine to an existing supported installation or use its built-in installer to select your original CD/ISO. Choose an installation directory and complete the installation. I used an ISO for my installation; keep it available in case the selected installation mode needs it for certain assets.

Load a mission, verify that the controls and audio work, and make sure you can save and reload. If performance is poor, use the diagnostic guide linked at the end of this article before reducing the graphics settings or increasing clock speeds.

## What did not work: forcing the V3D driver directly

One particularly helpful diagnostic was tracing a crash after explicitly setting both `MESA_LOADER_DRIVER_OVERRIDE=v3d` and `GALLIUM_DRIVER=v3d`:

```text
MESA: error: Couldn't get V3D core IDENT0: Invalid argument
MESA-EGL: warning: egl: failed to create dri2 screen
Segmentation fault
```

The system had two DRM card devices and a render node:

| Device on my Pi | Kernel driver |
| --- | --- |
| /dev/dri/card0 | v3d |
| /dev/dri/card1 | vc4-drm |
| /dev/dri/renderD128 | v3d |

A system-call trace showed a V3D-related ioctl failing with EINVAL on the VC4 display device, card1. This was evidence that our forced-driver configuration was not correctly handling the device arrangement. It does not establish that the unmodified engine had the same device-selection bug.

The useful lesson is that opening a DRM card successfully does not necessarily mean it is the 3D GPU. On a Pi, the display controller and the rendering hardware are separate components. Mesa normally handles the relationship between them. Letting Mesa select the driver and only overriding the advertised API versions worked better in this case.

## Step 7: Create the desktop shortcut

Now that the game is installed, I don't want my son to have to open a terminal and type the Mesa environment variables every time. Once the version-override launch is working, make a desktop entry with the two environment variables:

```bash
mkdir -p ~/Desktop

cat > ~/Desktop/EarthSiege2.desktop <<DESKTOP
[Desktop Entry]
Name=EarthSiege 2
Exec=env MESA_GL_VERSION_OVERRIDE=3.3 MESA_GLSL_VERSION_OVERRIDE=330 "$HOME/Games/EarthSiege2/Engine/Herculan"
Path=$HOME/Games/EarthSiege2/Engine
Icon=applications-games
Terminal=false
Type=Application
Categories=Game;
DESKTOP

chmod +x ~/Desktop/EarthSiege2.desktop
```

This keeps the workaround specific to EarthSiege 2. It does not change the Mesa settings for Morrowind or any other application. Double-click the **EarthSiege 2** icon to launch the engine; choose to execute the launcher if prompted.

If the computer uses a separate account for the kids, make sure the engine and game data are accessible from that account and create the shortcut with the appropriate paths there as well.

## The result

I successfully compiled and ran the engine natively on ARM64, installed the game, and played missions. Before the graphics fix, the game was borderline unplayable after underclocking the Pi. With the final two environment variables, the GPU utilization monitor showed substantial activity. We then sat down in front of the Pi and played EarthSiege 2 on its connected monitor. It ran flawlessly in our testing, with smooth gameplay.

The result is especially interesting given that my Pi was still underclocked. I had initially worried that the Pi's raw horsepower just wasn't enough, but software and graphics compatibility were much bigger issues. I plan to test it further at stock clocks once the new power supply and active cooler are installed.

There's still a caveat: the OpenGL version override is not a guarantee that every mission or rendering feature will work correctly. But the ability to run this game on the Pi without Wine, x86 emulation or changes to the engine's source is a satisfying result, and it makes me interested in trying other native engine reimplementations.

## Other articles in this series

- [Running Morrowind on a Raspberry Pi 5 with OpenMW](/2026/12/29/Running-Morrowind-on-a-Raspberry-Pi-5-with-OpenMW/)
- [Diagnosing GPU acceleration problems on a Raspberry Pi](/2026/12/29/Diagnosing-GPU-acceleration-problems-on-a-Raspberry-Pi/)

## References

- [HERCULAN project, installer documentation and source](https://github.com/kevinfoley/Herculan)
- [ImGui.NET native build v1.90.8](https://github.com/ImGuiNET/ImGui.NET-nativebuild/tree/v1.90.8)
- [Microsoft's .NET installation script documentation](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual)
- [Mesa environment variables, including the GL/GLSL version overrides](https://docs.mesa3d.org/envvars.html)
- [Raspberry Pi documentation: power supplies and getting started](https://www.raspberrypi.com/documentation/computers/getting-started.html)
