---
layout: post
title: "P4.6t1 and t2 Testing: New Terrain Generations"
date: 2026-11-28
---

*The sections on what changed are written by Claude, from the P4.6t1 and P4.6t2 handoffs and commits. The owner's thoughts are the owner's.*

![The flow of a Breakthrough on the new terrain](../assets/images/2026-11-28-new-terrain-generation/gan-0247_breakthrough_8-2_flow.jpg)

*A Breakthrough played on the new terrain. The EDF (blue) deploys at the top and has to get two suits off the bottom edge, where the Choir (red) deploys. The EDF took the massif in the middle first. The Choir's assault group attacked up its slope and died there, and the EDF broke out down the east lane to win in round 13. Choir losses: 23 of 30. EDF losses: 2 of 12 suits.*

### What a stamp is

MBAT's battle maps are generated, not hand-made. The generator lays down ground, then lays **stamps** on top of it: the big terrain pieces, like a crater, a ridge, a canyon or a slush river. P4.6t1 and P4.6t2 rebuilt how stamps work. Neither one changed a game rule. Both are about what the generated ground looks like and how it's laid out.

Between them, the map generator went from version 4 to version 11 in two days, November 14 and 15. The review fixes afterward made version 12, which is what the battle above was played on.

### P4.6t1: stamps with shape and size

t1 added no new art. Before it, stamps had no size and no height profile of their own. After t1:

- **Stamps have a shape and a height.** Each one has a footprint, either an area or a line, and a height profile, so a crater can have a rim and a ridge can rise to a crest.
- **Stamps have a size.** Every stamp is large, medium or small, and each map type says how many of each it gets.
- **Landforms.** A new class of stamp, laid at most once a map, such as the great crater.
- **Caves are stamps now.** On ordinary maps, a cave is laid like any other stamp, with its roof and entrances.
- **The crevasse was dialed way down.** It had been everywhere.
- **More variety in the art.** A stamp can draw from a mix of art kinds instead of one, and a new rule lays patches of a minority kind among the main one.

Measured on 290 generated maps, before t1 and partway through it (after its first big content change):

| Measure | Before t1 | Partway through t1 |
|---|---|---|
| Stamps a map | 23.5 | 16.9 |
| Large / medium / small | none were sized | 3.5 / 5.1 / 4.8 |
| Crevasses a map | 14.8 | 0.8 |
| Maps with a landform | 0 | half |
| Hexes at the lowest level | 32.6% | 14.7% |

Fewer stamps, but bigger and more deliberate ones. And a lot less of the map sits flat at the bottom. The rest of t1, including caves and a rule against laying the same stamp too often, brought the count down further, to the 14.5 a map that t2 started from.

### P4.6t2: passes, roads and new landforms

- **Stamps are laid in passes.** Large stamps go down mostly early, small ones mostly late.
- **Stamps can have parts.** A big stamp can carry smaller pieces anchored to it.
- **Roads lead somewhere.** Every road now runs in from the board's edge. Its inner end gets a pad, almost always with three to six buildings on it, and on a map with a site, the road ends within two hexes of it.
- **Pipelines.** A pipe runs between a pump station and a tank yard.
- **Paths that follow low ground,** for features like dry washes.
- **Thirteen new natural stamps,** among them gullies, pressure ridges, step scarps, pit chains, dry and wet deltas, frozen tarns, dry washes, rayed craters, ejecta rays, saddle ridges and broken crevasses.

| Measure | Before t2 | After t2 |
|---|---|---|
| Stamps a map | 14.5 | 18.7 |
| Roads that reach the board's edge | 0 of 232 | 201 of 201 |
| Road ends with a building pad | 0 | 116 |
| Pipelines | 0 | 32 |
| Maps with no open lane between the two sides | 65 | 54 |

### The stamp catalog

The generator now has 74 stamps to draw from: 37 terrain features, 24 sites and 13 parts. Every one is a row of data, so adding a stamp, or a whole planet's set, doesn't need new code.

**Terrain features**, by size:

| Size | Stamps |
|---|---|
| Landforms (large, at most one a map) | valley, long crevasse, great crater |
| Large | plateau, ridge, escarpment, basin, canyon, frozen tarn |
| Medium | hill, mesa, spine, saddle ridge, embankment, gulch, crevasse, broken crevasse, dry wash, dry delta, wet delta, slush river, impact crater, rayed crater |
| Small | knoll, butte, hummocks, small crater, pan, gully, pressure ridge, step scarp, pit chain |
| Caves | cave entrance, small cave, medium cave |
| Networks | road, pipe |

**Sites** are the built places a mission is fought over: arcology block, relay mast, sensor mast, extraction plant, reactor hall, AIDA vault, FOB works, command bunker, repair shed, launch field, launch pad, drop field, fuel tank farm, ammunition bunkers, causeway, battery emplacement, detention compound, reeducation hall, preaching ground, headquarters block, planetary headquarters, surveillance dishes, listening array and observation tower.

**Parts** only appear as pieces of another stamp: the building pad at a road's end and what stands on it (cargo stacks, container yard, industry block, antenna mast, dome cluster, barricade line, berm line, pipe rack), the pump station and tank yard at each end of a pipeline, the pits in a pit chain, and the ejecta rays around a rayed crater.

### What's next

The rule while t1 and t2 were built: no tuning dials move until both are done and the maps have been looked at and played. They're done now. The maps get played, and then the dials get tuned. After that comes P4.7.

### The owner's thoughts

Even though I'm on break from major development work, I'm still playing through MBAT and testing out the new map generations and the Choir shield re-dial and some driver updates, which showed in the game I played tonight.

The game tonight lasted double the usual number of turns, included EDF losses (which doesn't usually happen) and took place around a central massif and a Great Crater in the northern part of the map. It's a good example of how the maps are changing and becoming more interesting to fight in, in preparation for some map scoring changes coming in P5, which will add defensive emplacements on maps based on individual hex scoring.

What you also see above are general improvements to the enemy AI driver: before, every mission was a rout. I chose to end this one early by taking the exit because I'd already lost two important Frames, my main Scout and my main Combat Frame, and there were still a lot of heavy-hitters on the board from the enemy.

The enemy positioned itself around the southern edge, which was my objective, and placed a heavy fire element there with multiple long-range units, and multiple shielding units. Then the enemy assault element pushed forward onto the massif, which I had taken with my fast units early on in the game.

It was a slugfest, and the Choir units kept breaking contact to let their shields recharge, then attacking again. Right now the Choir has basically no answer to EDF artillery though - they have a unit ready to go (an Air Defense unit that can intercept incoming artillery fire) but I haven't put it in their Element lists to actually deploy into the game yet.

I want the game to be difficult, but not impossible: one of the biggest challenges is balance. In a game where you're expected to almost always be outnumbered 2:1, you've got to make some sacrifices and take some strategic points in the map. My hope in the new map generator is that the maps gain a lot more character.
