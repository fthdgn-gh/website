---
title: "Engstrom, Part V: Getting a Full Race onto a PS Vita"
slug: engstrom-part-5
date: 2026-12-31T05:00:00+03:00
description: From 3 frames per second to 20, without taking a single car out of the race
summary: The first race on the PS Vita ran at 3 to 5 frames per second. This is how it got faster, and why the obvious suspects turned out to be innocent.
tags:
  - engstrom
  - juiced
  - ps vita
  - homebrew
  - performance
  - profiling
  - game development
---

{{< read-in >}}

[In the last part]({{< relref "engstrom-part-4" >}}) I said that the smallest device makes the decisions. This is the story of that device.

The PS Vita has a processor running at 444 MHz, if you ask it nicely. A game can use three of its four cores. Of its 512 MB of memory, about 356 MB is available to us. The game I wanted to run on it needed a decent PC back in 2005.

On the evening of the 28th of November, the first race ran on it. Six cars, a full track, everything in its place, and all of it drawn correctly.

At 3 to 5 frames per second.

## What a frame costs

To get 30 frames per second, everything has to be done in 33 milliseconds. Mine were taking around 200.

The obvious suspect is the physics. Six cars, each with a tyre model and a suspension, on a processor like that... It turned out to be about 9 milliseconds. Not free, but not the problem either.

The problem was much more boring. A race draws about 2,100 things in every frame: a piece of road, a building, a wheel, a window. For each one, the processor has to tell the graphics chip what to draw and how. That telling took around 80 microseconds.

80 microseconds is nothing. 2,100 times 80 microseconds is 170 milliseconds.

## Taking the wrong road, on purpose

I need to explain how I got there. Everywhere else, Engstrom draws through SDL's GPU API, which needs Vulkan underneath. The Vita doesn't have Vulkan, but there is an impressive project called vkvita that provides it. Which meant that I could run my existing code on the Vita, almost as it was.

And it worked! It took one evening, and it's the reason I had a correct picture to look at that early. But every draw had to pass through two layers, each one doing its own bookkeeping, and that's where the 80 microseconds went.

There was another option, [vitaGL](https://github.com/Rinnegatamante/vitaGL), which most of the Vita ports use. It meant writing the graphics part again, just for this device. Before doing that I wanted to be sure, so I wrote a tiny program that does nothing but draw 2,000 things in the same way a race does. With vitaGL each one took 18 microseconds.

That was enough to decide. This is where the "three small doors" from the previous part paid off, because I could replace one of them without the game noticing.

## The shaders were fat

While testing, I noticed something else. Even with very few things on the screen, some of them were very slow to draw.

A shader is a small program that runs for every pixel. On a PC, I have a big one that can do everything: fog, transparency, a few debug views. If a surface doesn't need some of it, it just skips that part. A modern graphics card doesn't even notice.

The Vita notices. So it got its own shaders, one for each kind of surface, each containing only what that surface needs. In a test with 500 small surfaces, this is how long a frame took (17 ms is as fast as the screen can go):

| Surface | Shared shader | The Vita's own |
|---|---|---|
| Plain | 137 ms | 17 ms |
| Textured | 218 ms | 21 ms |
| Tarmac | 267 ms | 50 ms |

By the way, the Vita compiles these shaders itself, on the console. The compiler is a bit moody. On some perfectly valid shaders it only says "fatal internal error". One of the reasons turned out to be that I had named a variable `row`.

With its own graphics code and its own shaders, the same race ran at about 10 frames per second. Two to three times as fast, and still not good.

## Ask the machine, not yourself

At this point I had a list of ideas. All of them sounded reasonable, and I could have spent a week on them. Instead, I made the game run small experiments on itself during a race, switching between them every 10 seconds.

The best one was this: draw everything as usual, but let each thing touch only a single pixel. The processor does all of its work, and the graphics chip does almost nothing. If the graphics chip was the bottleneck, the game would suddenly become fast.

It didn't change at all.

So by now the graphics chip wasn't the one holding us back, and every hour I'd have spent on making pixels cheaper would have been wasted. The limit was the processor, and the number of times it had to say "draw this". From there on I only had two questions: can I say it faster, and can I say it less often?

## Saying it faster

This part is a collection of small things. Don't set what's already set. Don't send a value that hasn't changed.

My favourite is the check for that last one. To see if the values had changed, I was comparing two blocks of memory with `memcmp`, a standard function that you'd expect to be as fast as possible. On the Vita, the version in the standard library compares one byte at a time. Comparing them as numbers instead, four bytes at once, was faster.

All of these together took my share of each draw from about 13 microseconds to 9.5, and the race to somewhere between 15 and 23 frames per second.

There were also things that had nothing to do with drawing. A menu was looking for its background movie in every frame, and when there wasn't one, it searched the whole memory card again. Another one was looking up the same logo over and over. On a PC you'd never see it, the disk is too fast. That's how I ended up with a rule for all platforms: no file access inside a frame, ever.

## Saying it less often

About a third of all those draws weren't even for the main picture. They were for the reflections on your car. To make the paint shiny, the game draws the surroundings in six directions, over and over. On the Vita, it now draws one direction per frame and goes around in turns. The reflection is a few frames late, and I dare you to spot it.

Then there was rain. A wet race ran at 8 to 9 frames per second, and about a third of the time went to the water spraying from the wheels. The original has a detail setting for exactly this, meant for the weaker computers of 2005. I turned it down on the Vita. Together with another fix, for a brightness measurement that made everything wait for the graphics chip, the race became twice as fast. The developers had already been there, 21 years ago.

The biggest one was the track. If ten pieces of a track use the same material, there is no reason to draw them one by one. You can glue them together once while loading, and draw them all at once. On a PC, the draws for the track went down from somewhere between 360 and 660 to between 170 and 290. And this isn't a trick for the Vita, every platform does it now.

## Where it ended up

| Race | Before | After |
|---|---|---|
| Dry, 6 cars | 3-5 fps | 15-23 fps |
| Wet, 4 cars | 8-9 fps | 20-23 fps |
| First career race, dry, 2 cars | | 29-31 fps |

These are different races, so don't read the table from top to bottom. The dry one was last measured before the tracks were glued together, for example, so it should be a bit better by now. I just haven't measured it again.

It's not 30 yet, not where it matters. But it's playable, and it's the whole game: the career, the movies, the music, the same number of cars, and the same physics running 60 times a second. Nothing was taken out of the race. What we gave up is some water, a bit of sparkle in the paint, and some freshness in a reflection.

It isn't perfect, either. On one track, some distant hills were drawn black with pieces missing, only on the Vita. It's still on the list, written down like everything else.

## What I took from this one

**The obvious suspects were innocent.** It wasn't the physics, and once the shaders were fixed, it wasn't the pixels either. The experiments were cheap, and guessing would have been expensive.

**The first version didn't have to be the right one.** The road with vkvita was a dead end for speed, but it gave me a correct picture to compare with. When the new one drew something wrong, I knew what right looked like.

**The slow device makes the others better.** The glued tracks, the files that aren't read in every frame... Every platform has them now, and I'd never have looked for them on a PC.

## The end of the road

So that's five parts. We opened an archive with no names in it, turned a text file into a car, argued with the original in centimetres, went to eight platforms, and squeezed all of it into a handheld from 2011.

If I had to put the whole project in one sentence, it would be this: write down what you know, measure what you can, and be honest about the rest.

None of this happened alone. Thanks to the people who kept Juiced alive all these years with their tools and mods, to the ones behind SDL, VitaSDK, vitaGL, vkvita and all the open homebrew tools, and to Juice Games, for making a game that's still worth all this trouble.

If you have a copy of Juiced lying around, [Engstrom is here](https://github.com/fthdgn-gh/Engstrom). Go and lose a pink slip or two.
