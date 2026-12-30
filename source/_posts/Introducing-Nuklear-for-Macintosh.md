---
title: Introducing Nuklear for Macintosh
date: 2021-12-21 10:53:34
tags:
    - retro68
    - pce-mac-plus
    - nuklear
    - macintosh
    - retro
    - dev
---

## The motivation
GUI programming on old Macs can be pretty painful.
 
For some background, I am relatively new to Mac programming but experienced with programming in general. I have been doing a fair amount of programming using the Retro68 console recently, but now I'm looking to create some more GUI-based applications, so they can feel more "Mac-like".
 
I've been pouring through the books "Inside Macintosh: Macintosh Toolbox Essentials" and "Inside Macintosh: More Macintosh Toolbox" along with some other resources online, and have been playing around a bit manipulating the "MenuSample" test app from this blog post: http://www.toughdev.com/content/2018/12/developing-68k-mac-apps-with-codelite-ide-retro68-and-pce-macplus-emulator/.
 
I formed some opinions as I got started: 

- programming against the Macintosh Toolbox is cumbersome, difficult to use
- for example, even creating a textbox to handle input on the screen requires multiple steps across multiple files (res file definition + handling in code and the code is non-trivial compared to how one might do it today)
- it is difficult to define layouts and respond to size changes. adding lots of elements to a window and dealing with them is pretty hard
- this is probably hindering the creation of at least a subset of new Mac apps that could be getting developed... Personally I think there is a lot of interest but the barrier to entry is high
- GUI programming has advanced a lot in the last 30 years and even basic GUI libraries do a lot more for the programmer these days
- Programmers writing software for Macs in the 80s and 90s were heroes. It's amazing what they accomplished with the tooling and resources that they had

To prove myself wrong, I have spent some time playing with getting some of Mac sample apps working with Retro68, such as: https://github.com/CamHenlin/TESample -- check out how much code is required just to get a text area working! We can do better!

## What can we do about it?
There are a lot of modern micro UI libraries aimed at embedded devices or to be embedded in other pieces of software. Some of these include:

- https://github.com/Immediate-Mode-UI/Nuklear
- https://github.com/ocornut/imgui
- https://lvgl.io/
- https://github.com/achimdoebler/UGUI
- https://github.com/rxi/microui

There are some others that I'm probably missing that would be mentionable as well, but all of these seemed like they would fit the bill.

## My expirements
I set on trying to create a QuickDraw back end for a few of these libraries using QuickDraw and targetting System 6 Macs. Here are a few of those repos:

- https://github.com/CamHenlin/nuklear-quickdraw
- https://github.com/CamHenlin/LVGLQuickDraw
- https://github.com/CamHenlin/UGUIQuickDraw
- https://github.com/CamHenlin/microui-quickdraw

My intents for these were:

- Get a POC working as quickly as possible to prove the idea is solid, get the source code online for others to look at.
- Fully functioning, easy to use and define, GUI
- only support 1 font up front - loading in other fonts from nuklear (or others) would require more complex image rendering that QuickDraw can't provide
- no image support of any kind - again, QuickDraw has limited facilities for handling images, I think PICTv1 only. this could happen in the future maybe, but someone would need to create a function to render at least BMPs using quickdraw (probably pretty easy tbh)
- b&w support only - again, might be easy to use color QuickDraw here, but I am personally more interested in coding for b&w Macs

## Results
After much expirementation and time I came to the conclusion that Nuklear would likely be the best fit in terms of these types of libraries due to the possibility for leveraging several built in QuickDraw commands to draw the UI. I think having a simple immediate mode GUI library is really nice and is going to be an excellent choice for building out small apps for Classic Macs rather than needing to dive in on the toolbox.

It took a lot of work to get things to the point of being usable despite Nuklear being the "most usable" out of box. These optimizations (from base Nuklear) include:

- All nuklear floating point math has been modified to be integer-based math. This was likely our single biggest performance increase as the 68000 processor does not have a floating point unit.
- Some UTF8 support has been removed (Macintosh doesn't support it anyways!)
- All nuklear color support has been removed and replaced with direct references to QuickDraw patterns
- The QuickDraw graphics layer has been optimized to draw as little as necessary. We're doing two things here: Between nuklear draw runs, we only draw commands that are changed from one run to the next. This results in us avoiding full window redraws when we are typing for example. The other thing we're doing is only copying over the bits of the screen that are changed during our double buffering operations.

After optimization, the UI performance is close to excellent. I was able to come to approximately 10x performance improvement from base Nuklear with these changes which was necessary to work well on an 8MHz Macintosh. Performance gains were quantified and verified using [this strategy for profiling Retro68 applications](/2021/12/21/Profiling-your-Retro68-application/index.html). Using the default system font and standard drawing routines I think also gives things a very "Mac-like" feel.

I have the https://github.com/CamHenlin/nuklear-quickdraw up with a small example application ready to build against -- the repo README file outlines the necessary steps to get started on your own changes and my other post (here)[] should help get you up and running with a development workflow. You can start developing your own Nuklear-based Macintosh application using this repo as a base today.

## Demo
<div class="pcejs pcejs-container">
  <div class="pcejs pcejs-loading-status">Downloading nuklear demo...</div>
  <div class="pcejs-border">
    <canvas class="pcejs pcejs-canvas" oncontextmenu="event.preventDefault()"></canvas>
  </div>
</div>

<p class="pcejs">press esc + &uarr; to zoom in, esc + &darr; to zoom out</p>
<script type="text/javascript" src="https://unpkg.com/pcejs-macplus@0.2.2/pcejs-macplus.umd.js"></script>
<script type="text/javascript" src="https://unpkg.com/pcejs-util@0.2.2/pcejs-util.umd.js"></script>
<script>
  // add a load progress bar. not required, but good ux
  var loadingStatus = PCEJSUtil.loadingStatus(
    document.querySelector('.pcejs-loading-status')
  );
  PCEJSMacplus({
    arguments: ['-c', 'pce-config.cfg', '-r'],
    autoloadFiles: [
      '/images/mac-classic.rom', // a macintosh rom file (you can use this one or any rom from an early macintosh eg. classic or earlier)
      '/images/nuklear-quickdraw-demo-hd.img', // a macintosh disk image (replace this file with your own)
      '/images/pce-config.cfg', // the PCE config file (edit and replace this file with your own)
      'https://unpkg.com/pcejs-macplus@latest/macplus-pcex.rom', // the PCE extension rom, from the pcejs-macplus package
    ],
    locateFile(filename) {
      // allows you to specify the absolute path to where the .wasm file is located (from the pcejs-macplus package)
      return 'https://unpkg.com/pcejs-macplus@latest/' + filename;
    },
    print: console.log.bind(console),
    printErr: console.warn.bind(console),
    canvas: document.querySelector('.pcejs-canvas'),
    monitorRunDependencies: function(remainingDependencies) {
      loadingStatus.update(remainingDependencies);
    },
  });
</script>

## That's great, but what can we do with Nuklear?
Using the project skeleton at https://github.com/CamHenlin/nuklear-quickdraw and [my Retro68 getting started guide](/2021/12/03/a-simplified-guide-to-development-using-retro68-and-pce-macplus/index.html), you can use Nuklear to develop GUI-based Macintosh apps with relative ease.

Everything that applies to the Nuklear documentation that you find online should work here -- if it doesn't there's likely a bug in my modified version:
- https://immediate-mode-ui.github.io/Nuklear/doc/index.html
- https://www.thecodingfox.com/nuklear-usage-guide-lwjgl -- this is a really good one, my go to
- https://dexp.in/articles/nuklear-intro/
- https://wiki.orx-project.org/en/tutorials/ui/nuklear
- https://www.youtube.com/playlist?list=PL3-G4vZDng04veWuMASV708VAnSKgV8PK

## Classic Macintosh Nuklear projects
Are you building a project using Nuklear on classic Macintosh? Let me know! I'll include it here.

- https://github.com/CamHenlin/MessagesForMacintosh
