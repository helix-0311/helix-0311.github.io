---
layout: post
title: "Terrain Generator v12, and Art Direction"
date: 2026-12-20
---

Greater complexity in the terrain generator with less 'busy' terrain, and a single art direction per world.

### Terrain Generator v12

The issue I've had in the past with the terrain generator is that it *does* generate interesting terrain. It also generates a *shit ton* of noise. The previous maps were good to fight on, but too busy to actually *look at*. I found myself going back to the non-terrain view in almost every fight just so I could see what was going on. Which... kind of defeats the purpose of developing terrain artwork in the first place, but also speaks to how effective the first terrain system was at communicating what a player actually *needed to know* about fighting on that particular map.

![A version 12 map](../assets/images/2026-12-20-terrain-generator-v12-and-art-direction/map-1.jpg)

*Map I played this afternoon, first v12 generation on mainline code.*

That same map, in v11, same seed:

![A version 11 map](../assets/images/2026-12-20-terrain-generator-v12-and-art-direction/map-v11.jpg)

*Map I would have played this afternoon, before the generator update.*

You can see a fair number of issues with the generator in the v11 map. The generator's doing a regional distribution of stamps, yes, but there's no exact budget per region. Which means some regions are effectively featureless (to my eyes) and some have multiple stamps layered over top of each other - which is how I originally designed it.

When I first wrote the stamp generator in September, I only wrote *one* stamp, and it was meant to be a proof-of-concept system. I continued work in P4 until I hit the need to re-work the stamp system again, having implemented a competing design with the idea of a hybrid approach - Mean Terrain Deviation - which actually measured terrain across a region and came up with some fairly reasonable distributions for the terrain in a given region.

The *problem* is, I **forced** the generator to meet the MTD by placing terrain in random locations and 'growing' it. A system that would soon be completely surpassed by the Stamp system.

The 12th version of the Terrain Generator system effectively completely undoes that work. There is no longer any minimum target to hit per map or per region. There are still some limits as to what types of terrain sprites can be drawn based on the region a map is generated from, but that's more to generate a consistent set of sprites.

Now, map generation completely relies on the Stamp system. Each stamp identifies several pieces of metadata:

| Field | Type | Area | Line | Ring | Block |
|---|---|:---:|:---:|:---:|:---:|
| `id` | String | Required | Required | Required | Required |
| `shape` | String | Required | Required | Required | Required |
| `area` | Integer pair | Required | — | — | — |
| `class` | String | Optional | Conditional | Conditional | — |
| `mix` | Object | Optional | Conditional | Conditional | — |
| `grid` | String array | — | — | — | Required |
| `legend` | Object | — | — | — | Required |

And here are the most common Optional fields:

| Field | Purpose | Default / accepted values |
|---|---|---|
| `name` | Human-readable stamp name | Optional |
| `size` | Generation size category | `small`, `medium`, `large` |
| `tags` | Selection and grouping identifiers | Optional list |
| `place` | Placement preference | Defaults to `anywhere` |
| `width` | Width in hexes | `1` or `[min, max]` |
| `radius` | Ring radius | `1` |
| `length` | Line length | `[min, max]` |
| `aspect` | Area elongation ratio | Defaults to `1` |
| `ragged` | Area boundary irregularity | `0.25` |
| `form` | Elevation profile | e.g. `massif`, `ridge`, `basin`, `pit` |
| `raise` | Relative elevation change | Integer or supported range |
| `level` | Absolute elevation | Integer |
| `flat` | Flat proportion of a profile | Fraction |
| `edge` | Outer body terrain | Class or weighted mix |
| `apron` | Surrounding terrain | Class or weighted mix |
| `apron_width` | Thickness of surrounding terrain | Integer |
| `lip` | Raised perimeter elevation | Integer |
| `lip_width` | Thickness of raised perimeter | Integer |
| `height` | Vertical height of placed terrain | Integer or range |
| `kinds` | Terrain class to terrain kind mapping | Object |
| `parts` | Child stamps for composite features | Array of objects |
| `doc` | Authoring notes and description | Optional |

The conditional requirements are as follows.

* Area requires a [minimum, maximum] hex count. It can modify elevation alone.
* Line requires either class or mix, unless it specifies form or parts.
* Ring requires either class or mix.
* Block requires a rectangular grid and a nonempty legend mapping characters to terrain classes.
* class and mix are mutually exclusive for non-block shapes.

What does that actually look like?

```
{
  "id": "great_crater",
  "name": "Great Crater",
  "shape": "area",
  "size": "large",
  "tags": [
    "impact",
    "landform"
  ],
  "area": [200, 400],
  "aspect": [1, 1.2],
  "ragged": 0.1,
  "form": "annulus",
  "flat": 0.5,
  "raise": [2, 3],
  "edge": {
    "light_obstruction": 60,
    "heavy_obstruction": 30,
    "rough_ground": 10
  },
  "lip": [2, 3],
  "lip_width": [2, 3],
  "apron": "light_obstruction",
  "apron_width": [3, 4],
  "place": "high",
  "kinds": {
    "light_obstruction": {
      "boulder_scatter": 1,
      "upslabs": 1
    },
    "heavy_obstruction": {
      "crag": 1,
      "seracs": 1
    },
    "rough_ground": {
      "talus": 1,
      "rubble": 1
    }
  },
  "doc": "A LANDFORM STAMP (the owner, 2026-11-14: a landform that shapes 
a ring-like crater): a bowl of 200 to 400 hexes, its floor two or three 
levels below the ground it is laid on, a rim two or three hexes wide 
round it, two or three levels up at its crest by the bowl and falling 
away outside, and three or four rings of light ejecta over the rim and 
past it."
}
```

This is one stamp; there are now about 25 of them. Additionally, v12 makes the stamps more regionally aware; v11 would allow all the stamps to be placed in and around a central stamp (typically a 'landform' tag, like the massif or the great crater shown in the example).

So now, the map's regions get a share of stamps, and an overflow budget exists if one area is simply too clear for the generator.

With v12, we have actually established a general, but variable average terrain mix. Some maps will be genuinely open (especially in the Ice Plains hexes) and some maps will be genuinely rough terrain to move through. But no more mandatory minimums, and while I'm still playtesting this version of the generator, I already have v13 ready to go if I need it, which moves the terrain into families and degrades them in passes, leading to even more terrain variation, but the terrain picker will obey *rules* on which terrains are placed where, and why, so that the terrain is more readable to the player.

### Art direction

You'll also notice that the maps have changed: there's one consistent underlayment now on each planet. Ganymede does have 'dark lag' as an area, and I'm hoping the move to Unity will help me bring that back, but eliminating multiple underlayments allowed me to reduce total terrain sprite volume by 87% with a few other changes to the terrain system.

If nothing else, though, this helps greatly with map readability and helping it look like one cohesive whole; before, there were multiple colors a map could be at the hex base, and the human eye interprets that as 'a different kind of thing'. It was especially bad when two of the same hexes were put together, each on a different hex base, because you'd expect them to be different, but they are not.

### What's next

![An in-Unity render of a battlesuit firing its rifle](../assets/images/2026-12-20-terrain-generator-v12-and-art-direction/p11-the-frame-firing-close.jpg)

*In-Unity render.*

Additionally, experimental work has begun on the Unity Bridge. The good news is that the main stage is just acceptance and functionality testing: can Unity easily read from the game state, process engine data in the current format it's in, and handle the art pipeline without a complete redesign. All that is only about 1,500 lines of code. No engine work.

The biggest risk was how Python calculates Line of Sight; Unity doesn't handle terrain in *exactly* the same way, so it was an open question what our margin of error would be on sight information. Just the sight test was also about 1,500 lines of code.

As an experienced programmer, I cannot stress how important it is to program and separate the portions of your program - whatever that is - appropriately. MBAT is fully segregated:

* UI/Graphical
* Engine
* Map Generation
* Data
* All the Builders (Suit/Vehicle/Weapon/Ammunition/etc.)

You can open the Suit Builder without starting the main application. Likewise, you can generate a map without running the game, and you can kill the game process and the UI still stays operational; when the game process resumes, the UI becomes functional again.

Why... do that?

Because it means that I don't have to 'port' anything to Unity. I don't even have to change wxPython either, both UIs stay fully operational (the issue is keeping them in sync). Even if you aren't thinking about porting to Unity, intra-program segmentation is a really good idea, because it means you can change things in one area without re-doing a bunch of work elsewhere in the code. You present what is effectively an API inside your own program, and the only time you have to touch something beyond the scope of your API is when the API itself changes.

Unity (or Godot, if I decide to run that) simply fits over top of the Python engine using the defined Interface classes. I *know* those classes have all the requisite information to run the game because **wxPython** already uses them and that's how I play the game, currently.

That means that I can rapidly prototype:

* A completely new rendering pipeline, exploiting some of an actual graphical engine's capabilities.
* A procedural terrain mesh pipeline that simply reads in the actual map data from the engine and makes a prettier, procedurally generated one that doesn't use hexes.