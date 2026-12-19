---
layout: post
title: "Some Renders, and Astra"
date: 2026-12-19
---

A new direction being considered for MBAT, given how things are shaping up.

It's been a few weeks, and I still haven't restarted active development. Instead, I've been going through and playtesting, considering the development pipeline, and most importantly, inspecting my tech stack.

When I started this game, it was meant to flesh out the construction of a specific portion of another game project I was working on, an RPG with the working title FantasySim. When I got to P5 in that game, I realized that I had done no conceptual work on what military units and battles would look like, so I started MBAT. It was originally supposed to be small-scale.

Then MBAT took on a life of its own. I built MBAT on the same tech stack that FantasySim uses because I wanted the technology to transfer easily: campaigns, a war map, battles and so on. All of that was supposed to port cleanly into FantasySim, and it still does for the most part.

However, as MBAT has become more and more my main focus, the tech stack just isn't cutting it. wxPython especially is a bit of a problem to work with considering some of the information it has to represent to the player, and my conclusion over the last six or so weeks of gameplay testing is that the isometric view is *good*, but it isn't *great*.

So anyway, I spent the last three weeks learning C# and programming in Unity, which is both easier and harder than I expected. I built a small card game—no mechanical transfer into MBAT, just familiarity with how Unity works and how projects should be structured. I also worked with Claude on how 'this is how I'd do it in Python' translates to 'this is how I *should* do it in C#'. The good news is I have a background in C++, which really helps with C#, though it's closer to Java than C++. The bad news is that I've kind of fallen in love with some of Unity's features and capabilities.

For example, I could make an MBAT actually render. An example is below.

### The renders

This is a rough draft, the first render we worked on. Claude had done a render of the Warhammer, but I didn't like it too much. It looked too robotic, a little too clunky. So I took that and started working on the design language for MBATs, and this is what Astra and I came up with for the Warhammer instead.

![Chevy's Warhammer](../assets/images/2026-12-19-some-renders-and-astra/Warhammer-Chevy.jpg)

*PFC Luis "Chevy" Miguel Chavez's Warhammer, custom paint scheme.*

### Astra

I also spent some of that time letting Astra 6.3 play MBAT, and the results are... astonishing. Astra won. Claude has never won that I can recall. Not once. It's fought to a Draw a few times. Astra's first mission dropped 6 Frames into a Deep Strike against roughly twice that number of Choir and it didn't lose a single Frame. Impressive, to say the least.

I've also been starting to work on the design language of the 3D modeling pipeline, and unfortunately, that combined with the work I've been doing in Unity in the last several weeks has led me to the conclusion that wxPython just isn't going to cut it.

### What's next

The next post will introduce a *slightly* more polished version of a Frame that's been often talked about, but never seen.
