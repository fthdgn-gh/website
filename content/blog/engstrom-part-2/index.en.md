---
title: "Engstrom, Part II: What Makes Juiced Handle Like Juiced"
slug: engstrom-part-2
date: 2026-12-31T02:00:00+03:00
description: A text file, a tyre model, a few surprises, and opponents that don't play fair
summary: Every car in Juiced is a text file. This is how that file becomes something you can drive, and why your opponents have more gravity than you do.
tags:
  - engstrom
  - juiced
  - car physics
  - tyre model
  - game ai
  - game development
---

{{< read-in >}}

[Previously]({{< relref "engstrom-part-1" >}}), we opened the game's archives, found a small text file that describes a Nissan 350Z, and agreed on a rule: write the behaviour down first, then implement it. Now let's make that file drive.

If I had to pick one thing that has to be right in this project, it's this. You can forgive a racing game for a missing particle effect. If the car doesn't feel like it did back then, it's a different game with the same cars in it.

## A car is a text file

There are 59 cars and car variants described this way, and each one is readable with Notepad. Mass, weight distribution, the engine's torque curve, gear ratios, springs, dampers, the grip of the tyres, how far the wheels turn... It's all there.

What the file doesn't tell you is what happens sixty times a second:

1. Look at the pedals and the steering.
2. Let ABS and traction control interfere, if the car has them.
3. Pick a gear, if the gearbox is automatic.
4. Find out what the wheels and the body are touching.
5. Add up all the forces: gravity, suspension, tyres, engine, brakes, air.
6. Move the car by one step.

For that last one the game uses a method called RK4. Instead of asking "what are the forces now?" once and jumping ahead, it asks four times along the step and blends the answers. It costs more, but stiff springs stay calm.

## Four patches of rubber

Everything you feel in a car goes through four small patches where the tyres meet the road. So the question that matters the most is: how much force does a tyre give?

It depends on slip. A tyre only pushes when it's not moving exactly the way it's pointing. Turn the wheel a little and the tyre slips sideways a little, so it pushes back. More slip, more force... up to a point. After that it lets go, and more slip gives you less.

Juiced uses a well-known formula for this, Pacejka's "Magic Formula". It really is called that, because it's not derived from physics, it's a curve that happens to fit real tyres very well. This is the core of it:

```
F = D · sin(C · atan((1 − E) · B · σ + E · atan(B · σ)))
```

`σ` is the slip, and `B`, `C`, `D` and `E` come from the car's file. They decide how quickly the force builds up, how high it goes and how it falls off afterwards.

The game combines both kinds of slip, sideways and lengthwise, into that single `σ`. That is why you can't brake as hard as possible and turn as hard as possible at the same time. The tyre has one budget and you're spending it on two things.

The formula misbehaves when the car is almost standing still, so below 8 m/s the game doesn't use it at all. It switches to plain sliding friction and blends the two between 8 and 10 m/s. The same thing happens when the slip gets too large. A good part of how a slide feels in Juiced comes from that blend, not from the famous formula.

## The numbers that aren't realistic

So far this could be a simulator. Then you start looking at the numbers.

**Gravity is per car.** Each file has a `LocalGravity`. The game's base gravity is 10 m/s² and the 350Z multiplies it by 1.5, so it lives on a planet with 15 m/s². The suspension and the tyres are scaled with it. The car is planted, it falls quickly after a jump, and it has more grip than it has any right to.

**You can't end up on your roof.** After every frame, the car's tilt is limited to 60 degrees. On top of that, an invisible spring is always pulling the car upright, even on a banked road.

**The same air for everyone.** The format has a value for air drag, but no car file sets it. So every car uses the default, 1.55, from a hatchback to a supercar.

None of these are mistakes. This is a team making a game that's fun to drive, and hiding the tricks well enough that you don't notice.

## The ones that look like mistakes

Some others, though... I think they just slipped through.

My favourite is about the tyre upgrades. You buy better tyres, and they give your car more sideways grip. Now, the game also has tyre wear: as you slide, the grip goes down a bit. To calculate that, it remembers the tyre's original grip and multiplies it by the wear.

The thing is, it remembers the grip from *before* the upgrade was applied. So at the first proper slide of the race, the worn grip is written over the upgraded one, and the bonus of the tyres you paid for is gone until the end of the race.

Brakes have something similar. The first time you touch the brake pedal, all four wheels get the brake strength of the last one, which is a rear wheel. On most cars this makes the front brakes weaker than what the file says.

And there is also a piece of code to stop the car from pitching too far, which only acts beyond an angle that its own calculation can never reach. It has been running every frame since 2005 and it has never done anything.

So what do you do with these when you rebuild the game? You keep them. All of them. If I "fixed" the tyres, cars would grip more than they did in the original, and every race would play differently. A bug that shipped 21 years ago is not a bug anymore, it's how the game handles.

## Your opponents don't play fair

The other cars use the same physics you do. The game's AI presses the same pedals and turns the same wheel. With two exceptions.

**They have more gravity.** The game multiplies the opponents' `LocalGravity` by 1.2. They are pressed onto the road harder while their inertia stays the same, which means more grip. You get a small adjustment too, but it's only 0.05: up for rear-wheel drive cars, down for the four-wheel drive ones.

**They are on rails, sort of.** When an opponent is faster than 10 m/s and close enough to its racing line, the game simply moves the car towards that line. Not with steering or with a force. It changes the car's position directly, by up to 80 centimetres every second. If you've ever wondered how they come out of a corner so neatly, this is a part of the answer.

There is a rubber band as well. An opponent behind you gets more skilled, and one ahead of you gets less skilled and lifts off the throttle a bit, more so the further away it is.

But I don't want to be unfair to them, because there is also something lovely in there. Every driver has a sort of panic meter. When you sit right behind an attacking driver, it fills up, and the fuller it gets the more likely they are to make a mistake: a wobble, or a full spin. That "!" you see flashing above a car is the meter being almost full. You're not imagining it, you really can pressure them into an error.

## Sixty times a second

There is one last thing that affects how it all feels: time.

The original normally moves the cars once per frame, and it's capped at 60 frames per second. My display runs at 120 Hz. If I did the same thing, the physics would run in different steps depending on the screen you have, and a small difference in every step means a car that handles differently.

So Engstrom always steps the physics at exactly 60 Hz. If your screen is faster, the cars are drawn somewhere between the last two steps. The motion is smooth, and the handling doesn't care about which device you're on.

## But is it right?

Everything above is written up in [`car-dynamics.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/formats/car-dynamics.md) and [`opponents.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/formats/opponents.md), including the parts that are still open.

When it was all in place, I drove it and it felt right. Frustrating at times, but faithfully so.

The trouble with "it felt right" is that it isn't worth much. Of course I wanted it to feel right. So in the [next part]({{< relref "engstrom-part-3" >}}) we'll put the two games side by side and measure the difference, in centimetres. It turned out there was something wrong with the nitro, and it was the measurement that found it.
