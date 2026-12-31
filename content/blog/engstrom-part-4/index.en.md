---
title: "Engstrom, Part IV: One Codebase, from Windows to the Switch 2"
slug: engstrom-part-4
date: 2026-12-31T04:00:00+03:00
description: Three small interfaces, one very small console, and a list of surprises
summary: The same game runs on a PC, a phone, a PS5 and a Switch 2. About 95% of the code has no idea which one it's on. The rest is where the stories are.
tags:
  - engstrom
  - juiced
  - porting
  - cross platform
  - sdl
  - homebrew
  - game development
---

{{< read-in >}}

In the [first part]({{< relref "engstrom-part-1" >}}) I said that I wanted to play Juiced on every device I own. In the [second]({{< relref "engstrom-part-2" >}}) and the [third]({{< relref "engstrom-part-3" >}}) we made sure that what we're playing is actually Juiced. Now it's time for the absurd part.

Engstrom runs on Windows, Linux and macOS, on Android phones, on iPhones and iPads, and as homebrew on the PS5, the PS Vita and the Switch 2. They have different processors, different graphics APIs, and different opinions about what a file is.

I didn't write the game eight times, obviously. So how much of it is different?

## Three small doors

The C++ code of the project is about 121,000 lines. The parts that talk to the graphics, the window, the input devices and the sound are less than 6,000 of them. That's about 5%.

The rule behind this is simple: **the game never sees the platform.** It only sees three interfaces.

- `gfx::Device` draws things. Here is a texture, here is a mesh, draw it like this.
- `platform::` gives a window, the input devices, the time and the folders.
- `audio::Output` plays the sound that the game has already mixed.

The code that decides how a car slides or how an opponent panics has no idea if it's on a PC or on a phone. It can't even ask.

To be fair, it's not perfectly clean. Networking, threads and finding the game's folder also need to know a bit about the system, and Android wants a little Java. But each of these is behind a plain header of its own, so the mess stays where it is.

Behind the doors, [SDL3](https://www.libsdl.org/) does most of the heavy lifting. It handles the window, the input and the sound everywhere, and its GPU API talks to Vulkan, Direct3D 12 or Metal for me. If you're starting something like this today, I can recommend it without hesitation.

## Let the smallest one decide

There is a mistake that's very easy to make here: you design everything on your comfortable PC, and later try to squeeze it into the small device.

I did it the other way around. The smallest target for the full game is the PS Vita: a 32-bit handheld from 2011, with 512 MB of memory. So the interface for graphics only offers what the Vita can do, and everything else has to live with that.

It sounds like a limitation, and it is, but it's a good one. If your interface fits the smallest device, it fits all the others for free. There are a few more rules that come from the same place:

- **Files are read one field at a time.** It's tempting to load a file and say "this block of memory is now a car". It works on the machine you wrote it on, until you meet a processor where the sizes and gaps are different.
- **Results can't depend on the last decimal.** Different processors and compilers round numbers slightly differently. The recorded races from the previous part drift apart on another machine, so there I compare finishing times and order, not exact positions.
- **Small devices lose resolution and effects.** Never cars, never rules, never physics. A race on the Vita is the same race.

## One long night

If the doors are in the right place, going to a new platform is mostly about building the thing. The commit history is quite funny in that regard.

On the 28th of November, at 01:11, there is a commit for macOS. At 02:09, less than an hour later, there is one called "PS5: build setup, first try". At 02:22 I asked the console for 2 GB of memory. At 02:24 there is another commit, because the console said no. By 03:15 there was an automatic build for it. And in the evening of the same day, the first Vita commits show up.

The Switch 2 came a week later, and Android and iOS after that.

Of course, "it starts" and "it works" are two very different things. This is where the remaining 5% comes to collect its debt.

## The 342nd draw

After I updated SDL, the game started crashing on Windows, in the middle of a race.

The new version had started to prefer Direct3D 12 over Vulkan. With Direct3D 12, the textures you want to use have to be listed in a table first, and SDL's table for the texture settings has 2,048 places. Before writing to it, SDL checked if the table was full.

A draw in a race writes 6 entries at once. After 341 draws, 2,046 of the places are taken. Is the table full? No, there are 2 places left. So draw number 342 writes its 6 entries into 2 places, and that's the end of the race.

The right question wasn't "is it full?", it was "is there room for *this*?". You only find out once you draw enough in a single frame. I fixed it with a small patch in our build, and also went back to asking for Vulkan by name.

## Everyone has their own rules

Most of the surprises weren't bugs. They were just devices doing things their own way:

- **The PS5** doesn't tell a program its own name. The very first thing the game did was to look at its own path to find its files, and there was nothing there.
- **The Galaxy Z Flip7** restarted the game when you folded it. Its two screens have different pixel densities, and Android's default answer to that is to close the app and open it again.
- **The iPhone** doesn't really expect a game to quit. When I returned from the program, like every C++ program since the beginning of time, I was left with a black screen. Now it closes itself properly.
- **Some GPUs can't read the game's textures.** Juiced stores a lot of them in DXT, the standard format on PC. Where that isn't supported, they are unpacked while loading, and they take four to eight times more memory.

## Three ways to not find a LAN game

My favourite ones are about LAN races, because the code was correct on all of them, and it still didn't work.

Finding a game on the network is simple in theory. One device shouts "is anybody there?" to everyone, and the host answers.

**Android** throws these shouts away to save battery, unless the app says that it wants them. So a phone could join a game, but if it was the host, nobody could see it.

**The PS5** doesn't let a program choose any port it wants. The one that the original game uses was refused, along with nearly all the others I tried. In the end one fixed port worked, and also any port that the console picks by itself. So the search had to learn to look there as well.

**The Switch 2** was the sneakiest. Its Wi-Fi goes to sleep when nothing is being sent, and while it's asleep it hears almost nothing. I measured it: 1 out of 25 searches got through. But if it sent something every now and then, all of them did. So now, while you're hosting a game, the console sends a single byte to your router about seven times a second. It's just there to stay awake.

## A phone has no buttons

Getting the picture onto a phone was the easy half. Juiced was made for a keyboard or a controller, and a phone has neither.

For the menus, I didn't want to draw a fake controller on top of the screen. You just touch the game's own menus. The game already knows where it drew each row, so it can tell which one is under your finger.

For the races, you tilt the phone like a steering wheel, and the pedals are under your thumbs. The layout changes with the type of race: in a sprint the biggest button is the gear shift, because that's what a sprint is about. In a show off there is one that presses the gas and the brake together, for burnouts.

All of this ends up in the same place as a key or a trigger. The game only sees "steering, 30% to the left", and doesn't know that it came from a tilted phone.

## Not everything is tested

Every time I push a change, all of these versions are built automatically, so I know right away if I broke one of them. But a build that succeeds isn't a game that works, and I only have two hands.

So, to be honest about it: I haven't measured the speed of a full race on the Switch 2 yet. LAN hasn't been tried on an iPhone. On the PS5, the picture can stutter the first time an effect is used. These are written down in the documents too, right next to the things that work.

## Was it worth it?

Nobody needs a 2005 racing game on eight platforms. But every new one found something: a bug that was hiding on the others, an assumption that I didn't know I was making. The code is better because of the PS5 that refused, and the phone that folds.

And seeing it start on a new device is still the best part of the whole thing.

There is one device I skipped over, though. I said that the smallest one decides, and then I didn't tell you how it went. The first race on the PS Vita ran at 3 to 5 frames per second. In the [last part]({{< relref "engstrom-part-5" >}}), we'll go and fix that.

The details of this part are in [`architecture.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/port/architecture.md), and each platform has its own page next to it.
