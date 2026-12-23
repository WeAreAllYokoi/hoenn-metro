# Hoenn Metro

One subway station that every town shares, and one train that goes everywhere. It's a mod for
[Emerald Expansion](https://github.com/WeAreAllYokoi/pokeemerald-expansion) game servers on ADMG-101.

**This is a prototype, and its code isn't here yet.** You can't build or play anything from this repository today. This
page says what we're trying, what has worked, and which SDK pages to read if you want to try something like it.

## What it's for

We build mods like this one to show romhackers what's possible, and to find what the
[Emerald Expansion SDK](https://github.com/WeAreAllYokoi/eesdk) is missing. This one asks two questions:

- **Can a new place look like anything you can paint?** A map in Emerald draws from 1,024 small tiles in 13 palettes
  of 16 colors. We're painting the station in the Godot editor instead, in full color. The game still handles the
  walls, the doors and the people.
- **Can one place join a whole world?** Players from every town would meet in the same station and leave by the same
  train, each to their own stop.

## How far it is

| Part | State |
|---|---|
| A new map added by a mod | Works in our test, on a game server |
| A picture of a station in place of the map's tiles, with the game's own characters drawn over it | Works in our test, on a game server |
| Walls that stop the player on that map | Built, not tested yet |
| The station, painted in Godot | In progress |
| The painted Godot scene shown in the game | Not started |
| Entrances in towns, riding the train, and its stops | Not built yet |

The test showed one flat picture, not the painted scene. A mod can already show its own Godot view, but the game gets
none of the player's buttons while it's open. Letting players walk around in the station takes a change to ADMG-101 that
isn't finished.

## What to read now

The test is built on these parts of the SDK. Each links to its guide or reference page:

| To do this | Read |
|---|---|
| Add a map and move the player there | [Maps](https://github.com/WeAreAllYokoi/eesdk/blob/main/wiki/Maps.md) |
| Choose where players can walk | [MapBuilder](https://github.com/WeAreAllYokoi/eesdk/blob/main/docs/sdk/reference/Maps/MapBuilder.md) |
| Know when the player enters your map | [Events](https://github.com/WeAreAllYokoi/eesdk/blob/main/wiki/Events.md) |
| Follow the game's camera, so your picture moves with it | [Presentation](https://github.com/WeAreAllYokoi/eesdk/blob/main/wiki/Presentation.md) |
| Run your code when one of the game's functions runs | [Game functions](https://github.com/WeAreAllYokoi/eesdk/blob/main/wiki/Game-functions.md) |

Showing the picture itself uses a part of ADMG-101 that doesn't have a public guide yet.

If you only want players to travel between towns, you don't need to wait for this mod. The SDK's
[fast travel](https://github.com/WeAreAllYokoi/eesdk/blob/main/wiki/Fast-travel.md) already has ticket sellers and a
list of destinations.

ADMG-101 isn't public yet, and neither are the packages the SDK builds against. You can read the SDK's source and
guides now, but you can't build a mod with them until ADMG-101 is released.

## Art

There's no art in this repository yet, and no Nintendo art will be added. If the station uses pieces from the game,
such as its vending machines, the mod will read them from the player's own copy.

The station's own art is from [Modern Exteriors](https://limezu.itch.io/modernexteriors) by
[LimeZu](https://limezu.itch.io/), a paid pack. The license that comes with it lets you use and edit the art in your
own projects, open source ones included, if you credit LimeZu. It doesn't let you resell the pack or pass it on, so the
pack itself won't be here. To paint with the same pieces, you'll need your own copy.

## License

[MIT](LICENSE). Modern Exteriors keeps its own license, described above.
