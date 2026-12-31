---
title: "Engstrom, Part I: Rebuilding a 2005 Game Without Copying It"
slug: engstrom-part-1
date: 2026-12-31T01:00:00+03:00
description: How do you rebuild a game you don't have the source of, and end up with code of your own?
summary: I wanted to play Juiced on every device I own. There is no source code, so I rebuilt its engine. But how do you do that without copying it?
images:
  - banner.png
tags:
  - engstrom
  - juiced
  - reverse engineering
  - game development
  - file formats
  - c++
---

{{< read-in >}}

![Engstrom](banner.png)

Juiced is a street racing game from 2005, made by Juice Games and published by THQ. I wanted to play it on every device I own. Not just on my PC, I mean on my phone, on the PS5, even on the PS Vita. An absurd goal, I know.

The PC version is a 32-bit Windows program, and I don't have its source code. So for the last six weeks or so I've been working on [Engstrom](https://github.com/fthdgn-gh/Engstrom), a new engine that reads the files of your own copy of Juiced and plays the game natively. The career, the arcade races, split screen and LAN all work, though I'm still checking it against the original, part by part.

There is a lot to tell, so this is going to be a five part series:

1. **Rebuilding a 2005 game without copying it** (you are here)
2. [What makes Juiced handle like Juiced]({{< relref "engstrom-part-2" >}})
3. [Proving it, instead of feeling it]({{< relref "engstrom-part-3" >}})
4. [One codebase, from Windows to the Switch 2]({{< relref "engstrom-part-4" >}})
5. [Getting a full race onto a PS Vita]({{< relref "engstrom-part-5" >}})

## Two kinds of files

A game is a program and its data. The data is the cars, the tracks, the textures, the sounds and the menus. The program is what gives all of that meaning.

Engstrom replaces the program and leaves the data alone. There isn't a single file from the game in the repository. You bring your own copy, point Engstrom to its folder, and it reads what it needs from there.

That leaves two problems. First, I have to be able to read the data. Second, and this one is a lot harder, I have to know what the original does with it.

## Opening the first box

Most of Juiced's data sits in `.dat` files. There are 132 of them, with 27,161 files inside. The format turned out to be a friendly one: a small header, a table with 20 bytes per file, and the contents as zlib chunks of up to 32 KB each.

There is one catch, though. The table doesn't have any file names in it. It only has a number for each one, calculated from the name:

```python
def name_hash(name):
    s = name.lower().encode("latin-1")
    h = 0
    for i in range(len(s) - 1):
        for j in range(i, len(s)):
            h += (s[i] + i) * (s[i] + 7) * (s[j] + 19) * (s[j] + j)
    return (h & 0xFFFFFFFF) % 0xEE6B2800
```

The game never needs the names. It already knows it wants `dynamic_350z.txt`, so it calculates the number, `0x4129E89F`, and looks that up in the table. If you ask the same question you get the same answer: 818 compressed bytes that turn into a 2,379 byte text file describing how a Nissan 350Z behaves.

But if you *don't* know what to ask for, all you see is a list of numbers, and you can't calculate your way back from a number to its name. This is where the community saved me. [Ekey's tool](https://github.com/Ekey/JCED.DAT.Tool) comes with a list of known paths, and it puts a name on 25,573 of those files, about 94% of them. I also compared the output of my reader with that of another community tool, jTommy's JuicedUnDAT, and they matched byte for byte.

People have been taking care of this game for years. I didn't start from zero, and I want to be clear about that.

## Reading a file is not understanding it

That 350Z file is plain text, so you would think that's the easy part. Here is a shortened example in the same format, with numbers I made up:

```
[BeginWheel]
WheelId 0
WheelRadius 0.33
BrakeMu 1.2
[EndWheel]
[BeginWheel]
WheelId 1
[EndWheel]
```

What is the radius of the second wheel?

A reasonable reader would say "not set, so use the default". That reader would be wrong. The game keeps a single record on the side while reading. `[BeginWheel]` doesn't clear it and `[EndWheel]` just copies whatever is in there. So the second wheel gets everything from the first one, and its radius is 0.33.

Nothing in the file tells you this. If you get it wrong, there is no error and no crash either. You just get a car that feels a bit off, and you go looking for the problem in your tyre physics.

This is the real work in a project like this. The formats are the easy half. The behaviour is the other one, and it lives only in the original program.

## Write it down first

So, how do you take behaviour from a program without taking its code?

Studying the original is reverse engineering, there is no fancier word for it. What matters is what you do with the things you learn. We settled on one rule early on, and the whole project stands on it:

> Write the behaviour up in a document, then implement it from the document, in our own structure.

The documents say what the game *does*: what is calculated, from which data, in what order, with which numbers. They don't say how its code is organised. The original's function names, its addresses and its code are not in the repository.

For the example above, the document says this:

> **Values carry over.** [...] a block starts from the previous block's values [...] and an empty block repeats the one before.

And the code that implements it is ours, with a comment pointing to that document.

This does more than keep things tidy. Engstrom has to run on machines the original never heard of, so a line by line translation would drag along every assumption a 2005 Windows program makes. And when something is off, I can ask two separate questions: is the document wrong, or is the code not doing what the document says?

The documents are in the repository too, under [`docs/formats`](https://github.com/fthdgn-gh/Engstrom/tree/main/docs/formats). If you ever want to write your own Juiced tool, you can start from there and ignore my code completely.

## Prove it or mark it

The second rule came out of pain. In the beginning, some of the notes had guesses in them. Reasonable ones, too. The problem is that a guess looks exactly like a fact once it is written down. Then you build something on top of it, it doesn't behave like the game, and you spend your time looking everywhere except the note, because the note is the thing you trust.

So now a statement is either proven or it carries a label: **Open:**. Proven means that it was followed through in the original's behaviour, confirmed on the data files, or seen in the running game. Everything else gets the label, with no shame attached.

You can search for it. As I'm writing this, there are more than a hundred of them in the format documents. I like that number. It doesn't mean the project is a hundred mistakes away from being done, it means I know where the unknowns are.

## About the AI in the room

If you look at the commits, you'll see Claude as a co-author. I built this together with Claude Code, and I don't want to hide it. A project of this size in this amount of time would not have happened otherwise.

It also makes these two rules more important, not less. An AI can write a very convincing guess, and it can write ten of them before you finish your coffee. "Prove it or mark it Open" is a good rule for people, and it is an essential one for this way of working. So is having something to check the result against, which is what the third part is about.

## And the name?

One of the districts in the game is called San Ricardo. In the game's own files, though, its tracks, routes and cameras are all filed under a different name: `Engstrom`. If you only play the game, you'd never see it. For a project that is built on reading those files, it felt right.

## Next

So now we can open the box, and we have a way to write down what we find in it. In the [next part]({{< relref "engstrom-part-2" >}}), we'll take that little 350Z file and turn it into something you can drive. It has a tyre model, a few surprises, and opponents that don't play fair.

Until then, the project is [here](https://github.com/fthdgn-gh/Engstrom) if you want to take a look.
