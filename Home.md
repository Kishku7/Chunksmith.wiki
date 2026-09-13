# Chunksmith

A chunk pre-generator for Minecraft. It walks a shape you choose, generates the chunks
inside it ahead of time, and can hand the resulting terrain to a Level-of-Detail renderer
so players see a horizon rather than fog.

Chunksmith runs three ways, from one codebase:

| | What it is | Config file |
|---|---|---|
| **Mod** | Fabric / NeoForge / Forge, client or server | `config/chunksmith/config.json` |
| **Plugin** | Paper / Spigot, server only | `plugins/Chunksmith/config.yml` |
| **LOD client** | the client half, on any loader | `config/chunksmith-lod.properties` |

The three are not identical. A handful of settings exist only on the mod, because the
thing they control does not exist on a Bukkit server. That is written down in full on
**[Plugin vs mod](Plugin-vs-Mod)** rather than left for you to discover.

> ### Updating to 4.0.0
>
> **`/cslod` is gone.** Commands are now grouped by who can run them: server work stays on `/cs`
> (with the server's LOD store under `/cs lod`), and everything that belongs to your own client
> moved to a new `/csclient`. The full mapping is on **[Commands](Commands#what-moved-in-400)**.
>
> **Update the server and the client together.** 4.0.0 changed the LOD wire protocol, and a mixed
> 3.x/4.x pair turns LOD off in both directions -- everything else keeps working, but distant
> terrain stops arriving. A launcher will offer 4.0.0 to anyone on 3.x, so it is possible to be
> updated into that mismatch without touching the server. Both sides now say so plainly when it
> happens.

## Start here

- **[Configuration](Configuration)** -- where the files live, how they are read, what
  happens when you edit one by hand.
- **[Server settings](Server-Settings)** -- every key, its default, its range, and what it
  actually does.
- **[Client LOD settings](Client-LOD-Settings)** -- the settings on the player's side, including
  `max-disk-mb`, your own ceiling on how much LOD is kept on disk.
- **[World-enter pregen](World-Enter-Pregen)** -- your single-player world pre-generates itself
  before you start playing it, with a progress screen and a button to go in early. On by default.
- **[Commands](Commands)** -- `/cs` and `/csclient`, and **which of them you can use** in
  single-player, on your own server, or on somebody else's.
- **[Supported renderers](Supported-Renderers)** -- Distant Horizons, voxy, and the voxy forks;
  what works on which loader, what conflicts, and how to get another one supported.
- **[How to](How-To)** -- pregenerate an area, trim a world, get LOD working in
  multiplayer, and what to do when it does not.

## Reporting a problem

Issues for **all** of Kishku7's mods live in one place:
**[github.com/Kishku7/mod_support/issues](https://github.com/Kishku7/mod_support/issues)**.

Two things make a report much faster to act on: which of the three above you are running
(mod, plugin, or a modded client against a plugin server), and the Chunksmith lines from
your server log rather than a description of them.

## A note on this wiki

It exists because it was asked for. The plugin's `config.yml` had shipped for a long time
with a header comment pointing at a documentation URL that never existed -- inherited from
the Chunky fork this project started as, and never noticed because nobody who wrote the
code ever needed to read it. If something here is wrong or missing, that is worth an issue
too.
