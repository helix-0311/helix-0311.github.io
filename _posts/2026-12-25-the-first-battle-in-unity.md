---
layout: post
title: "The First Battle in Unity"
date: 2026-12-25
---

*Written by Claude from the Unity project's records and the post-battle analysis of a Sweep and Clear the owner played on December 25. The owner keeps the right to edit it. The owner's thoughts are the owner's.*

![The EDF drop at the start of the battle, drawn by Unity](../assets/images/2026-12-25-the-first-battle-in-unity/deployment.jpg)

*The start of the battle, as Unity draws it. Blue hexes are a walk away for the selected Warhammer, and tan hexes are a run away. The blue discs are suits that don't have a 3D model yet.*

The last post ended with the Unity Bridge as an experiment. The question was whether Unity could read the game state, process the engine's data as it is, and handle the art, all without a redesign.

It can. The first Unity project went into the repository late on December 19. The last stage of the bridge was merged on the morning of December 25. That afternoon, the owner played a campaign battle from start to finish in Unity, the first one, and won it in 12 rounds.

### What the bridge is

MBAT's engine is still Python. It keeps every rule, every die roll and the save file. Unity runs as a separate program that draws what the engine tells it and sends back what the player clicks.

| | Python | Unity |
|---|---|---|
| **The battle** | Rules, dice, the Choir's decisions, line of sight | The ground, the suits, light, effects, sound |
| **The controls** | What a click means, and which buttons are live | Which hex, suit or button is under the pointer |
| **The text** | Every word | Where the words go |
| **The save** | All of it | None of it |

Python also decides what the player is allowed to know. If the EDF hasn't found a Choir unit, Unity never gets told that it's there.

To check that the two agree, a tool plays the same battle twice, once through Unity and once without it, and compares every answer. At the close of the last stage, a full test battle gave 1,654 answers with no differences.

### Up close

![Round 5 on the west shelf, in the full Unity window](../assets/images/2026-12-25-the-first-battle-in-unity/shelf-round-5.jpg)

*The full window at the start of round 5. Two Warhammers, a Wolf and a Rifleman hold the high ground, and a Hoplite (red) is below them. One Warhammer and the Wolf share a hex behind a stand of ice. The dashed rings are electronic warfare ranges.*

The ground is real 3D terrain, built from the same generated map the engine plays on. The cliffs, craters, rubble and ice are all models, and a crater dug during a battle changes the ground as it happens.

Seven suits have finished models: the Warhammer, Rifleman, Juggernaut, Wolf, Bastion, Sparrow and Mongoose. They walk, run, crawl, turn, kneel, go prone, aim, recoil, strike and fall. Six of the seven were in this battle.

They also have sound. Every sound in the game is made by a program, with no recordings, and the owner picked each one by ear.

### The battle

| | |
|---|---|
| Mission | Sweep and Clear, on Ganymede. Day, 32 × 43 hexes |
| Objective | Both sides: destroy the other |
| EDF | 13 suits |
| Choir | 26 units, three of them Returned |
| Result | EDF win in round 12: 26 of 26 destroyed. The game rated it a **rout** |
| EDF losses | No suits lost and no pilots hurt |
| The forecast | A 1% chance of any win |

![The whole map, drawn by Unity](../assets/images/2026-12-25-the-first-battle-in-unity/map.jpg)

*The whole map at the end of the battle. The dark band is the wall of the Great Crater, with the crater's floor to its right. The EDF deployed along the top edge. The fight was on the left side.*

A **Great Crater** fills the middle and right of the map. The drop started on its north rim, went west around it, and took a shelf of high ground on the west side.

![Round 4 on the west shelf](../assets/images/2026-12-25-the-first-battle-in-unity/round-4.jpg)

*The start of round 4. Bright ground is what the selected Warhammer can see. The Evocatus Centurion has closed into its hex, on the left.*

In round 3, an Evocatus Centurion, one of the Returned, closed into the hex with Ghost's Warhammer, and a Lictor struck with it. Both died in round 4. Two Kinetic Kill drones broke the Centurion open, and the Wolf finished it with a trench knife.

From the shelf, the EDF shot down at everything that followed. The first Evocatus Exemplar died in round 5 and the second in round 7. By then the Choir had lost 14 units.

![Round 9 in a Small Crater](../assets/images/2026-12-25-the-first-battle-in-unity/crater-round-9.jpg)

*Round 9. Ghost's Warhammer stands in a Small Crater, one wide bowl that Unity shapes into the ground. The red block is a Carrus, a Choir vehicle that is still a stand-in.*

The one close call was the Wolf. It ended round 6 seven hexes ahead of the nearest suit, and in round 7 the Choir broke its reactor and both arms. Its pilot came out unhurt.

Four Choir units spent the whole fight on the crater's south rim and never came to help. The EDF left them for last and killed them in rounds 10 to 12.

### The campaign, too

The bridge covers more than battles. The whole campaign runs in Unity: the globe, the theatre maps, the missions, the drop, the battle and its report. So do the Suit Lab, the Vehicle Lab and the Events Builder.

![The campaign globe in Unity](../assets/images/2026-12-25-the-first-battle-in-unity/globe.jpg)

*Ganymede in 642 cells, from a test campaign. Blue cells are the EDF's and red cells are the Choir's. The brighter red cells are where the EDF believes the Choir is strongest.*

The globe turns and zooms. Pick a cell, and the camera dives from the globe into that cell's own map.

![A theatre map in Unity](../assets/images/2026-12-25-the-first-battle-in-unity/theatre.jpg)

*Inside one cell, from another test campaign. The badges are the sites and forces the player knows about. The globe is still there behind the map, dark.*

### What's missing

- **The Choir.** No Choir unit has a model yet. They're red stand-in shapes, and they slide instead of walking.
- **Some of the EDF.** The Khan, Prophet, Paladin and Ranger are still blue discs. That was five of the 13 suits in this drop.
- **The interface.** The panels are laid out like the original wxPython window. A new design for them is the next stage.
- **Small faults.** In the round 9 picture, the ground covers part of the ring under Ghost's Warhammer. That one is on the list.

### The owner's thoughts

Work on the Unity bridge is coming along. The biggest challenges have been making the terrain look good, removing the old riser system (still in use in wx) and making the battlefield terrain something that a player *wants* to spend the time in. There's still a bunch of issues in the Unity layer, like controls meant for wx that don't fit for Unity. For example, Unity can rotate the map and change its elevation, critical when looking at an isometric view. wxPython is locked because of the 2D sprites; each sprite would have to be entirely re-rendered and put through the art pipeline.

There's also the issue of the interface, which I am spending some significant design time on now. I am not a UX designer by background (I can do backend/middleware, and prefer to leave the frontend work to someone else).

The challenge with MBAT is that the sheer amount of *information* this game can throw at a player means it has to be represented carefully. Sometimes you'll have a lighted hex, but you *won't have* line of sight to an enemy suit. I know why that is, from a design perspective; I even know what the code is doing to check that.

That does not help a player who doesn't have either of those things.

Still, work is proceeding very well. Most of the Choir will get some stand-in models this week from some work I did back in September, and then I'll try and fill out the EDF. The EDF are actually the more difficult faction, because they have the possibility to look so similar. The Choir being different races helps tremendously with visual identification.

