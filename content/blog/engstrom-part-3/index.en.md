---
title: "Engstrom, Part III: Proving It, Instead of Feeling It"
slug: engstrom-part-3
date: 2026-12-31T03:00:00+03:00
description: How do you compare two games that never do the same thing twice?
summary: The car felt right, but that isn't proof. So I put the original game and my version side by side and measured the difference in centimetres.
tags:
  - engstrom
  - juiced
  - testing
  - measurement
  - car physics
  - game development
---

{{< read-in >}}

[Last time]({{< relref "engstrom-part-2" >}}) we turned a text file into a car. It has the tyre model, the strange gravity and even the bugs of the original. And it felt right.

But "it feels right" has a problem: you can't argue with it, and you can't improve it either. If I change something tomorrow and it still feels right, did I make it better or worse? I needed a number.

## The obvious way doesn't work

The first idea that comes to mind is simple. Record a drive in the original game, with every press of the pedals and every turn of the wheel. Play the same input back in Engstrom. See if both cars end up in the same place.

They won't. And the annoying part is, they wouldn't even if my version was perfect.

Think of a corner taken at the limit. If the car is one centimetre to the left, it touches the kerb a moment earlier. That turns it a tiny bit, so it arrives at the next corner at a slightly different angle, and ten seconds later it's in a wall. The input still belongs to a car that isn't there anymore.

The original doesn't repeat itself exactly either. It splits long frames into more physics steps, so its result depends on how long each frame took, and it seeds its random numbers from the time. Two runs drift apart within seconds, no matter how good the port is.

So comparing whole drives tells you that they're different, which you already knew. It doesn't tell you why, or by how much.

## Half a second at a time

The trick is to not let the error grow.

1. Take one moment from the original's drive: where the car is, how fast it's going, how it's turning, how fast each wheel is spinning, the engine speed, the gear.
2. Put Engstrom's car in exactly that state.
3. Give it the same controls the original had, for half a second.
4. Write down how far apart the two cars are.
5. Forget all of it, jump a quarter of a second ahead, and start again from the original's state.

Every window starts clean, so an error in one corner can't ruin the rest of the lap. A drive of about a minute gives you more than 250 small, independent experiments instead of a single hopeless one.

It also tells you *where* to look. Every window is labelled by what the car was doing: going straight, cornering, braking, in the air, touching a wall. If only the braking ones are bad, you know which part of the code to open.

## First, check the ruler

Before measuring anything with a new ruler, you should check the ruler itself.

So the first car I compared Engstrom with was Engstrom. I recorded one of its own drives and ran it through the same process. The answer should be zero, and it was very close to it: the median was 0.01 cm. If that number had been 5 cm, everything after it would have been worthless, and I'd have blamed the physics for it.

I can't recommend this step enough. It's boring, and it's the reason I can believe the rest.

## Finding something to compare with

Now I needed a drive from the original.

It turns out the game ships with a few. If you leave it alone at the title screen, it starts playing demo races, and those are recordings of the original's own cars. Perfect!

Well, no. The recordings keep the car's position only four times a second. The throttle is stored in thirds, and the brake is just on or off. There is no speed in there at all, so I had to calculate it from the positions. On top of that, the cars are driven by the AI, which, as you know from the last part, gets dragged towards its line.

I made one of Engstrom's own recordings just as coarse, to see what that alone would cost. It was around half a meter. The demo cars came out somewhere up to twice that, which means... nothing, really. It could be the port, it could be the recording. I wrote down "inconclusive" and moved on.

What I really needed was the original game itself, running, with somebody at the wheel.

## Reading a running game

So we wrote a small separate tool. While the original is running, it reads the state of the car from the game's memory at every frame and saves it to a text file. It only reads, and never changes anything in the game.

It sounds simple, but there is a trap in it. When you look at the car at the beginning of a frame, you see where it is *now*, but the controls you see next to it are the ones used for the step that has *just finished*. If you save the two together, every sample pairs a state with the wrong controls. It's off by one frame, about 17 milliseconds, and it's just enough to make a good port look slightly bad everywhere.

So the state of a frame has to be paired with the controls seen on the next one. It's the kind of bug you'd never find by looking at the results, because the results would look completely plausible.

Then I drove. A Nissan 350Z on East Angel, alone on the track, twice: once like a normal person, and once sliding around and pulling the handbrake as much as I could.

## The nitro

The results were already good. In the normal drive, half of the windows ended up within about 4 cm of the original.

But some of them were off by as much as 60 cm, and they had something in common: the nitro was on, and the engine was close to its limit.

I knew that nitro raises the engine's rev limit, and Engstrom did that. What I didn't have was *how* the original does it. An engine's torque is described as a curve, a list of points: at this speed this much torque, at that speed that much. The game doesn't just allow the engine to go beyond the last point. It takes that last point and moves it 45% further out.

It sounds like the same thing, but it isn't. When the last point moves, the line that leads to it gets stretched as well. So the engine makes more torque near the old limit, exactly where you are when you press the button. Without that, my car could fall behind by 2.5 m/s in half a second.

The fix was a few lines. For the worst tenth of the windows in the normal drive, the error had started at 16.2 cm. After the fix, it was 9.0 cm.

Nobody reported this one. I found it because a number was bigger than the numbers around it.

## Where it stands now

| Drive | Windows | Half of them are within | 9 out of 10 are within |
|---|---|---|---|
| Normal | 257 | 3.1 cm | 9.0 cm |
| Slides and handbrake | 261 | 3.0 cm | 11.4 cm |

To put that into perspective, a car doing 100 km/h covers almost 14 meters in half a second.

Some things turned out to be right without any fixing. Traction control and ABS act on the same frames as they do in the original, for example.

And some of it isn't there yet. The slides have a longer tail: when cornering or braking, one window in ten has the car turning at least 8 to 11 degrees per second differently. The windows with a gear change are also about twice as far off as the others. So something about tyres at high slip, the handbrake and the shifts is still not exactly right, and I don't know what it is yet. I've also only measured one car, and a rear-wheel drive one at that.

I'd rather show you this table than tell you that it's "just like the original".

## Keeping it that way

There is a second, simpler safety net. The repository has six recorded races in it, each with a file describing how it went: the finishing order, lap times, contacts, and where every car was every five seconds. After a change in the physics or the AI, those races are run again and compared.

It can't tell me if the handling is *correct*. It only tells me that something *changed*. But that's a question worth asking, because a change that was never meant to touch the handling shouldn't show up here at all.

The nitro fix changed all six. This time it was on purpose.

## What I took from this

If I start another project like this one, I'll build the measurement first. Not at the end, when everything is in place and I'm looking for confirmation, but at the beginning, when it can still tell me what to do.

You don't need to be rebuilding a game for this either. If there is one thing in your project that has to be right, find a way to put a number on it. And before you trust the number, measure something you already know the answer to.

[Next time]({{< relref "engstrom-part-4" >}}) we'll leave the physics alone, and talk about how the same code ends up running on Windows, on a phone, on a PS5 and on a Switch 2. The details of this part are in [`fidelity.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/port/fidelity.md), if you'd like to see the rest of the numbers.
