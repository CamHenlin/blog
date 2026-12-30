---
title: "Diagnosing GPU acceleration problems on a Raspberry Pi: a practical troubleshooting guide"
date: 2026-12-29 23:00:00
tags:
    - raspberry-pi
    - linux
    - retro
    - games
    - gpu
    - mesa
---

I recently put together a retro gaming computer for my kids using a 4 GB Raspberry Pi 5 and ran into the same surprising symptom with two very different games: they were much slower than I expected.

Morrowind running under OpenMW was struggling to reach 10 FPS outdoors. EarthSiege 2 running under the modern HERCULAN engine was even more frustrating, at times becoming borderline unplayable. Both engines were running natively on ARM64, so I initially assumed I was hitting the limits of the Pi's GPU or processor.

In both cases, I was looking in the wrong place. The critical question was whether the games were actually using the GPU at all.

This guide collects the troubleshooting steps I found useful, with a focus on Raspberry Pi 5, Mesa, and Linux desktop games. Much of the approach also applies to other systems with open-source Mesa drivers. It isn't a list of settings to enable all at once. The goal is to identify the failing part of the graphics stack and make the smallest application-specific change necessary.

For reference, my Pi was using 64-bit Raspberry Pi OS (Debian 13 / Trixie generation), a Wayland desktop with XWayland available, Mesa 26.2.8, and the VideoCore VII GPU. V3D reported OpenGL 3.1 and GLSL 1.40 through EGL. These are observations from that particular installation, not universal limits of every current or future Pi 5 driver.

## A quick troubleshooting map

| Symptom | First thing to investigate |
| --- | --- |
| Host utilities report LLVMpipe | System graphics driver or display-session initialization |
| Host reports V3D, game reports LLVMpipe | The application's actual rendering context, runtime and permissions |
| Flatpak only has problems on Wayland | Try the appropriate X11 backend with XWayland available |
| Game requires a higher GL or GLSL version | API compatibility; consider a scoped version-override test |
| A Vulkan or Zink test works but the game is slow | Confirm which Vulkan device and renderer the game actually uses |
| V3D initialization fails with an ioctl error | Inspect DRM device selection and native driver initialization |
| GPU acceleration is confirmed but FPS is low | Benchmark resolution, CPU load, power and thermals |

The distinction matters because forcing a GPU driver, forcing a windowing backend, and overriding an OpenGL version solve different classes of problems. None of these workarounds is universally appropriate.

## 1. Establish whether the host GPU works

From a terminal in the graphical desktop session:

```bash
sudo apt install -y mesa-utils vulkan-tools

uname -m
glxinfo -B
eglinfo -B
vulkaninfo --summary
```

The first three graphics tools tell you about different paths: GLX, EGL, and Vulkan, respectively. A successful GLX test does not necessarily imply that a game using EGL or Vulkan will work. In an EGL report there may also be multiple devices, including both hardware and software drivers.

| Renderer or device name | Interpretation |
| --- | --- |
| V3D / Broadcom VideoCore | Native Pi OpenGL hardware renderer |
| V3D via V3DV | Pi Vulkan hardware renderer |
| Zink on V3D | OpenGL translated to hardware Vulkan |
| llvmpipe / softpipe | CPU-based software rendering |
| Lavapipe or software Vulkan device (often reported as llvmpipe) | CPU-based Vulkan rendering |

Even `direct rendering: Yes` is insufficient by itself; software renderers can also be used in a direct-rendering context. Look at the renderer and device names.

If working over SSH, use the terminal inside the existing graphical session for display-dependent tests, or provide its appropriate display credentials. SSH-only sessions may not have access to an X11 or Wayland display. VNC can be useful for configuration, but disconnect it when benchmarking locally.

## 2. Check the *game*, not just a graphics test

Look for the application's rendering information in its log, debug overlay or terminal output. If you have source code access, log the active OpenGL context's `GL_VENDOR`, `GL_RENDERER`, `GL_VERSION` and `GL_SHADING_LANGUAGE_VERSION` strings after creating the context.

For a running application, Linux also gives you a few useful clues:

```bash
pid=$(pgrep -n -x Herculan) # Substitute the game's process name

top -H -p "$pid"

grep -Ei 'mesa|gallium|dri|vulkan|libGL|libEGL|LLVM' \
  "/proc/$pid/maps" | awk '{print $NF}' | sort -u
```

Heavily utilized LLVMpipe worker threads are a good indication that software rendering is involved. Loading a library called LLVM, however, does not prove that the application is rendering in software. Modern Mesa packages can combine several graphics drivers into shared libraries, so filenames alone are not definitive either.

Watch the GPU utilization if a system monitor provides it. Combine that information with the renderer reported by the game and actual FPS wherever possible.

## 3. Investigate Flatpak-specific failures

If the host works but a Flatpak does not, inspect its runtime and permissions:

```bash
app=org.openmw.OpenMW # Substitute the appropriate Flatpak ID

flatpak info --show-permissions "$app"
flatpak info "$app"
flatpak list --runtime
flatpak run --command=sh "$app"
```

Inside the sandbox:

```bash
ls -l /dev/dri
test -r /dev/dri/renderD128 && echo readable
test -w /dev/dri/renderD128 && echo writable
env | grep -Ei 'mesa|libgl|gallium|egl|vulkan'
exit
```

Check the actual device names on your machine. Flatpak uses its own runtime graphics libraries, so having a working host Mesa installation does not guarantee that the runtime works identically.

If genuinely missing GPU permissions, try a one-time launch with `flatpak run --device=dri "$app"`. Update the Flatpak and its runtimes with `flatpak update` if appropriate. Do not give every app unrestricted device or filesystem access just to troubleshoot one game.

Look for accidental software-rendering environment variables such as `LIBGL_ALWAYS_SOFTWARE=1`.

## 4. Test the windowing backend

Determine whether the application actually uses SDL, GLFW, Qt or another toolkit. Environment variables specific to one toolkit may do nothing for another.

For an SDL game, try native Wayland and X11 separately where supported:

```bash
SDL_VIDEODRIVER=x11 ./game
```

For an SDL Flatpak running on a Wayland desktop with XWayland available:

```bash
flatpak run --socket=x11 --nosocket=wayland \
  --env=SDL_VIDEODRIVER=x11 "$app"
```

This is the OpenMW solution, not a universal requirement to use X11. For GLFW games, investigate the platform selection supported by the project's GLFW version and build rather than setting SDL variables.

An application-specific Flatpak override can make a successful experiment persistent. For example, after testing the SDL X11 workaround:

```bash
flatpak override --user --socket=x11 --nosocket=wayland \
  --env=SDL_VIDEODRIVER=x11 "$app"
```

Use `flatpak override --user --show "$app"` to review existing user overrides. If you decide to reset all application-specific user overrides, remember that doing so will also remove other settings such as custom filesystem permissions; record them first. Be aware that granting X11 access reduces some of the isolation provided by native Wayland. Only apply it to applications you trust.

## 5. Check OpenGL and shader requirements

If the graphics hardware appears healthy but the game fails to create a context or falls back to software, compare the project's minimum OpenGL version and shader declarations with the versions advertised by V3D.

Some software requests a newer version than the features it actually uses. Mesa's version overrides can be useful as a narrowly scoped experiment. For a native OpenGL 3.3 application:

```bash
MESA_GL_VERSION_OVERRIDE=3.3 \
MESA_GLSL_VERSION_OVERRIDE=330 \
./game
```

For a Flatpak, pass the variables inside the sandbox:

```bash
flatpak run --env=MESA_GL_VERSION_OVERRIDE=3.3 \
  --env=MESA_GLSL_VERSION_OVERRIDE=330 "$app"
```

The second example is a general diagnostic option, not the fix that worked for OpenMW. Don't apply either command without checking what the game requires. A game that genuinely needs unavailable features must use a supported renderer, a compatible engine version, or a proper port to the available API.

## 6. Consider Zink if native OpenGL is not sufficient

Zink can run OpenGL through Vulkan. It is a useful alternative to try when the game's requirements exceed the normal V3D OpenGL path, assuming the Vulkan driver has the needed capabilities.

First verify Vulkan and then test Zink:

```bash
vulkaninfo --summary
MESA_LOADER_DRIVER_OVERRIDE=zink glxinfo -B
```

If the system has multiple Vulkan implementations, identify the installed Broadcom driver manifest:

```bash
ls /usr/share/vulkan/icd.d/
```

On my system it was named `broadcom_icd.json`. A one-time test can explicitly select that manifest:

```bash
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/broadcom_icd.json \
  MESA_LOADER_DRIVER_OVERRIDE=zink glxinfo -B
```

Use the installed filename on your machine. The same variables can be applied to a native game, or passed into a Flatpak if it has its own matching Vulkan runtime and manifest (host filesystem paths do not necessarily exist inside the sandbox).

However, Zink successfully detecting the hardware during a GLX test did **not** prove that HERCULAN was using it. Forcing Zink through `GALLIUM_DRIVER=zink` also caused crashes in my tests. The simpler native Mesa version-override approach worked much better for that engine.

## 7. Trace difficult device initialization failures

When a specific driver initialization error persists, use `strace` rather than trying increasingly random environment variables:

```bash
sudo apt install -y strace

ls -l /dev/dri/
ls -l /dev/dri/by-path/
id

for d in /sys/class/drm/card*/device/driver \
         /sys/class/drm/renderD*/device/driver; do
    echo "$d -> $(readlink -f "$d")"
done
```

For a native game, trace the launch:

```bash
strace -f -yy -e trace=openat,ioctl \
  -o /tmp/game-trace.log ./game

grep -E '/dev/dri|DRM_IOCTL' /tmp/game-trace.log | tail -80
```

This can reveal whether the application opened a GPU device, lacked permission, or issued an inappropriate request against the display controller. Device numbers can vary across boots and platforms. Do not hard-code them into system configuration or change their permissions indiscriminately.

On my Pi, for example, the device mappings were:

| Device | Kernel driver |
| --- | --- |
| /dev/dri/card0 | v3d (3D GPU) |
| /dev/dri/card1 | vc4-drm (display controller) |
| /dev/dri/renderD128 | v3d (render node) |

When I forced both `MESA_LOADER_DRIVER_OVERRIDE=v3d` and `GALLIUM_DRIVER=v3d` in HERCULAN, Mesa reported:

```text
MESA: error: Couldn't get V3D core IDENT0: Invalid argument
MESA-EGL: warning: egl: failed to create dri2 screen
Segmentation fault
```

The trace showed a V3D-related ioctl failing with EINVAL on card1, the VC4 display device rather than the V3D rendering device. This was evidence of a bad forced-driver initialization path, not proof that the kernel GPU driver was broken. Normal EGL tests were hardware accelerated. Ultimately, removing the forced driver settings and using the version overrides worked better.

Mesa can also provide more information without tracing every syscall:

```bash
LIBGL_DEBUG=verbose EGL_LOG_LEVEL=debug MESA_DEBUG=1 \
  ./game 2>&1 | tee ~/game-gpu.log
```

For Flatpak applications, use `--env=LIBGL_DEBUG=verbose`, `--env=EGL_LOG_LEVEL=debug` and `--env=MESA_DEBUG=1` with `flatpak run`.

## 8. Only then optimize graphics settings, power and cooling

Once hardware acceleration is confirmed, try reducing the resolution while standing in the same area of the game. If performance improves strongly, pixel rendering is likely an important bottleneck. If it barely changes, consider draw-call overhead, CPU simulation, frame caps, synchronization, or other bottlenecks.

Monitor the Pi during sustained gameplay:

```bash
watch -n 1 'vcgencmd measure_temp; vcgencmd get_throttled; vcgencmd measure_clock arm; vcgencmd measure_clock v3d'
```

Ideally, the throttling flags should be zero and the system should not be operating at thermal limits.

During my early tests the board reached 86°C, and the power supply produced undervoltage warnings. I temporarily reduced CPU and GPU clock limits rather than overclocking a thermally constrained board. That helped make the hardware more manageable, but did not fix software rendering.

A proper 5 V / 5 A-capable Raspberry Pi 5 power supply and active cooling are sensible for sustained gaming. I would restore stock clocks and verify stable power and temperature before considering any overclock. Higher advertised wattage on a laptop charger does not mean it can actually supply 5 A at 5 V.

## What I learned

| | OpenMW | HERCULAN |
| --- | --- | --- |
| Initial problem | LLVMpipe rendering, ~10 FPS outdoors | Native library missing, then slow gameplay with heavily loaded LLVMpipe threads |
| Distribution | ARM64 Flatpak | Native ARM64 .NET build |
| Main graphics workaround | Force SDL to X11 | Override advertised GL and GLSL versions |
| Result | Confirmed V3D renderer; steady 30 FPS at 1920×1200 in tested outdoor areas | Substantial GPU activity and visibly smoother gameplay in the missions tested; FPS not recorded |
| Caveats | XWayland availability, sandbox permissions, driver version, scene complexity | Experimental GL compatibility override and matching ARM64 cimgui dependency |

It is easy to look at a Raspberry Pi struggling to run a 25-year-old game and assume the hardware isn't fast enough. In these cases, the bottleneck turned out to involve software compatibility and the graphics initialization path. The biggest improvement came from fixing the rendering path, not from changing clocks, reducing the resolution or optimizing the game assets.

I think that is one of the neat things about modern engine reimplementations: they make it possible to bring a surprisingly capable library of classic PC games to a small, inexpensive ARM-based computer. They also make it possible to investigate and potentially fix compatibility problems rather than treating the original executable as a black box.

Neither of these setups required emulating an x86 processor, and both games became playable on the same inexpensive Pi. The two game-specific articles contain the complete installation instructions, including desktop shortcuts:

- [Running Morrowind on a Raspberry Pi 5 with OpenMW](/2026/12/29/Running-Morrowind-on-a-Raspberry-Pi-5-with-OpenMW/)
- [Running EarthSiege 2 on a Raspberry Pi 5 with HERCULAN](/2026/12/29/Running-EarthSiege-2-on-a-Raspberry-Pi-5-with-HERCULAN/)

## References

- [Flatpak command reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html)
- [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
- [Mesa environment variables, including the GL/GLSL version overrides](https://docs.mesa3d.org/envvars.html)
- [Raspberry Pi documentation: power supplies and getting started](https://www.raspberrypi.com/documentation/computers/getting-started.html)
