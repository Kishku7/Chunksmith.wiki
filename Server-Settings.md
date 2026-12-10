# Server settings

Every setting on the server side, in both spellings.

- **Mod** -- `config/chunksmith/config.json`, key in `camelCase`
- **Plugin** -- `plugins/Chunksmith/config.yml`, key in `kebab-case`

Set any of them in-game with **`/cs set <camelCaseName> <value>`** (the command uses the
mod spelling on both platforms). A change applies immediately and rewrites the file.

Settings marked **mod only** do not exist on the plugin, and the reason is on
[Plugin vs mod](Plugin-vs-Mod) -- it is never an oversight.

> **Before you tune anything: do not install an LOD renderer on the server.** Chunksmith sends LOD to
> clients itself and the player's own renderer draws it, so one here is not part of that path. It
> competes with pregeneration for the same CPU and duplicates the distribution; a server-side Distant
> Horizons additionally fills the console with `[SharedApi] No DH level provided ...` during
> `/csclient inject_dh`. From 3.18.1 the server prints a red ERROR banner when it finds one. Clients only --
> see [Supported renderers](Supported-Renderers#do-not-run-a-renderer-on-the-server).

---

## General

| Setting | `config.yml` | Default | Notes |
|---|---|---|---|
| `language` | `language` | `en` | Falls back to `en` for anything not shipped. An unknown code is refused rather than silently becoming English. |
| `continueOnRestart` | `continue-on-restart` | `false` | Resume an unfinished task when the server comes back up. |
| `forceLoadExistingChunks` | `force-load-existing-chunks` | `false` | Re-visit chunks that already exist instead of skipping them. Slower; see [How to](How-To). |
| `silent` | `silent` | `false` | Suppress progress broadcasts. |
| `updateInterval` | `update-interval` | `1` | Seconds between progress messages. |

## Throttling -- how hard Chunksmith is allowed to push

Pregeneration competes with the game for the server tick. These decide who wins.

| Setting | `config.yml` | Default | Range | Notes |
|---|---|---|---|---|
| `ioThrottle` | `io-throttle` | `true` | | The master switch for the throttle. |
| `throttleTargetMspt` | `throttle-target-mspt` | `150.0` | 54.0 - 1000.0 | Target tick time. Chunksmith backs off above it. 54 is a hair over vanilla's 50 ms tick. |
| `throttleTickBudgetMillis` | `throttle-tick-budget-millis` | `25` | 5 - 500 | Milliseconds per tick Chunksmith may spend. |
| `throttlePlayerReserveMillis` | `throttle-player-reserve-millis` | `20` | 0 - 200 | Milliseconds held back for players, never given to pregen. |
| `throttleCeilingMillis` | `throttle-ceiling-millis` | `150` | 60 - 2000 | Hard upper bound on a single tick's pregen work. |
| `throttleMaxChunkMillis` | `throttle-max-chunk-millis` | `750` | 100 - 60000 | A single chunk taking longer than this is treated as pathological. |
| `throttleMaxQueuedWrites` | `throttle-max-queued-writes` | `800` | 50 - 1000000 | Backpressure: pause generating when this many writes are queued. |
| `throttleMaxAddedChunks` | `throttle-max-added-chunks` | `0` | 0, or 1000 - 5000000 | 0 = no limit. |
| `throttleMaxHeapPercent` | `throttle-max-heap-percent` | `85` | 50 - 99 | Pause when heap use passes this. |
| `dispatchMaxConcurrent` | `dispatch-max-concurrent` | derived from CPU count | 1 - 4096 | Chunks generated at once. |
| `autoPauseOnOverload` | `auto-pause-on-overload` | `true` | | Pause automatically when the server is struggling. |
| `autoPauseGraceSeconds` | `auto-pause-grace-seconds` | `120` | 10 - 3600 | How long to wait before auto-pausing. |

## Settle -- **mod only**

Holds a freshly generated chunk in memory briefly so other mods that build on new land
get a chance to see it. Dropping a chunk the instant it is generated silently breaks them.

| Setting | Default | Range | Notes |
|---|---|---|---|
| `pregenSettle` | `true` | | Off is for a pure terrain pregen with nothing else listening. |
| `pregenSettleDelayTicks` | `40` | up to 600 | How long a chunk is held. |
| `pregenSettleRadius` | `7` | up to 16 | |
| `pregenSettleMaxHeld` | `256` | 16 - 1000000 | Cap on chunks held at once. |

These four **do not exist on the plugin**, and `/cs settle` is hidden there rather than
answering with a value it cannot honour.

## World-enter pregen -- **mod only, single-player**

Pre-generates a single-player world on entry, behind a progress screen, before handing you
control. Full page: **[World-enter pregen](World-Enter-Pregen)**.

MC 26+ on Fabric and NeoForge. A dedicated server has no world-entry moment, so these keys
are accepted and ignored there, and the plugin does not have them at all.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `worldEnterPregen` | `true` | | On by default. Off means worlds open the way they always did. |
| `worldEnterPregenRadius` | `4096` | 128 - 32768 | How far out to generate, in blocks. |
| `worldEnterPregenCenter` | `auto` | `auto` / `origin` / `spawn` / `x,z` | Where the radius is measured from. |
| `worldEnterPregenShape` | `circle` | `circle` / `square` / `diamond` / `hexagon` / `pentagon` / `triangle` / `star` | The outline to generate, centred on the same point as the radius (4.8.0). A finished square also counts as a finished circle; a finished circle does not count as a square. |
| `worldEnterPregenDimensions` | `overworld` | `overworld` / `nether` / `end`, a comma list, or `all` | Which dimensions to generate (4.8.0). They run one after another behind one screen; each keeps its own finished record. The Nether and End are centred on 0, 0. |
| `worldEnterLodHorizon` | `0` | 0 - 32768 | LOD horizon for the world-enter pre-gen, in blocks (4.4.0). Past it, chunks are built for LOD only and not saved. `0` is off. |

`worldEnterPregenCenter` is new in 4.3.0; before that it was always `0, 0`, so a world whose spawn
had been moved pre-generated the wrong part of itself. `spawn` follows the world's spawn point, read
when the run starts. `auto` (the default from 4.5.0) is `spawn` for a world that has never finished
a world-enter pre-gen, and the centre it finished around for one that has. **In a command the coordinate form needs quotes** --
`/cs set worldEnterPregenCenter "512,-64"` -- because an unquoted command argument cannot contain a
comma; the config file takes the bare form either way.

**A world that finishes is never pre-generated again** -- the completion is recorded beside
the world data, and it records the CENTRE as well as the radius. Leaving early with **Enter World
Now** records nothing, so that world simply continues next time; raising the radius, or moving the
centre so the area you want no longer fits inside what was generated, asks for more and starts it
again.

## LOD

| Setting | `config.yml` | Default | Notes |
|---|---|---|---|
| `lodEnabled` | `lod-enabled` | `auto` | `auto` / `true` / `false`. `auto` turns LOD on when a renderer is present. |
| `lodDhOverride` | -- | `false` | **Mod only.** Force the Distant Horizons path even when detection says otherwise. |
| `lodFromExploredChunks` | `lod-from-explored-chunks` | `true` | **New in 4.6.0.** Add the chunks players explore to the LOD store, not only what a pregen made. The one below. |
| `lodExcludedDimensions` | `lod-excluded-dimensions` | `none` | **New in 5.1.0.** Dimensions to build no LOD data for. The one below. |
| `lodBackgroundSend` | `lod-background-send` | `true` | **New in 4.7.0.** Once a client has everything its renderer draws, keep sending it the LOD beyond that, nearest first. The one below. |
| `throttleMaxLodQueue` | `throttle-max-lod-queue` | `512` | 16 - 100000. The depth at which the LOD governor engages. |
| `throttleLodDrainTo` | `throttle-lod-drain-to` | **`0`** | 0 is off. Above 0, stop generating until the renderer drains to this depth. The one below. |
| `lodIndexBudgetMb` | `lod-index-budget-mb` | **`2048`** | The one below. |
| `lodBackchannelPort` | `lod-backchannel-port` | `0` | 0 derives `game port + 1`. |
| `lodBackchannelBindAddress` | `lod-backchannel-bind-address` | empty | Empty follows the game's bind. |
| `lodBackchannelHost` | `lod-backchannel-host` | empty | Empty lets each client use the address it connected to. |

---

### `lodExcludedDimensions` -- no LOD for a dimension

**Default `none`.** New in 5.1.0. Chunksmith builds no LOD data for a listed dimension, either from a pregen or from
chunks players explore. The chunks themselves still pregenerate as usual.

```
/cs set lodExcludedDimensions the_end
/cs set lodExcludedDimensions "nether,end"
/cs set lodExcludedDimensions "twilightforest:twilight_forest"
/cs set lodExcludedDimensions none
```

- `overworld`, `nether` and `end` work for the vanilla dimensions. Other dimensions use their full id.
- A list, or an id with a colon, needs quotes. Do not put spaces in it.
- LOD already stored for a dimension is kept and still sent to players. To remove it, stand in that
  dimension and run `/cs lod reset`.
- A LOD horizon pregen (`/cs horizon`) will not run in a listed dimension.
- `/cs lod status` shows when a dimension is excluded.
- This covers what Chunksmith builds. Distant Horizons can still generate its own distant terrain.
- After you take a dimension off the list, running the same pregen again adds the missing LOD on the mod.
  On Bukkit/Paper a re-run skips existing chunks; they get LOD as players explore them.

### `lodFromExploredChunks` -- LOD for where players have been

**Default `true`.** New in 4.6.0. Before it, only a pregen wrote the LOD store, so ground a player explored
past the pregenerated area stayed blank in everyone's distant view. Now every fully generated chunk is
added the first time it is saved or unloaded (Bukkit/Paper: when it unloads), and
players already connected get it within about a minute -- no relog.

- Chunks already in the store are skipped, so a pregenerated area costs nothing extra.
- It costs roughly what a pregen costs per chunk, about 5 KB of disk each, and only once per chunk.
- `/cs lod status` shows `explored: N chunks added since start, M already in the store`.
- Works with C2ME (it unloads chunks its own way; Chunksmith catches them as they leave).
- **Not covered:** Moonrise, which replaces the whole chunk system. There a pregen is still the way to
  cover ground.
- Turn it off with `/cs set lodFromExploredChunks false` (`lod-from-explored-chunks: false` in
  `config.yml` on Bukkit/Paper).

---

### `lodBackgroundSend` -- the rest of the LOD, after what you need now

**Default `true`.** New in 4.7.0. A client asks for the LOD within the distance its renderer draws, around where
it stands, and that is served first, exactly as before. Without this, a player who joined and stood still
never received the rest of the store, and one who moved got new ground only after walking half a region.

With it on, every time a client that has finished downloading checks in (the client's `sync-interval-seconds`,
60 s by default), the server doubles the distance it serves that player, nearest first, until it reaches
16384 blocks. The next ring is only sent when the client is idle, so it never competes with the first download.

- It costs the player disk for LOD they would not otherwise have had, up to whatever the store holds within
  16384 blocks. A client's own disk cap (`/csclient`) still applies.
- One answer lists at most the 4096 nearest regions, so a very large store is not sent in full.
- Turn it off with `/cs set lodBackgroundSend false` (`lod-background-send: false` in `config.yml` on
  Bukkit/Paper) to serve only the area a client's renderer draws around where it stands.

---

### `throttleLodDrainTo` -- leave this at 0 unless you have measured your own machine

**Default `0`, meaning off.** New in 4.0.0.

Chunksmith watches how much LOD work the renderer still has queued, because voxy's ingest queue is
unbounded and never reports that it is saturated -- nothing pushes back on us, so we have to look.

What it does when that queue gets too deep is what this setting chooses:

- **`0` -- a governor, and the behaviour of every release before 4.0.0.** Dispatch is reduced by one,
  at most once per interval, never below one. It never stops, so generation and the renderer keep
  running together. On a machine with cores to spare this is the right answer.
- **Above `0` -- a barrier.** Stop dispatching entirely and let the renderer drain to that depth
  before resuming. Alternating rather than competing should win when there are no spare cores, which
  is the case that prompted this.

**The measurement argues against turning it on.** On a four-core client with voxy, the barrier ran
about **11% slower** than the governor, and it did not change how often the run paused -- the gap
between progress reports was the same shape in both. It costs throughput and buys no smoothness.

There is a second reason to leave it alone: on that same machine the queue never came close to
`throttleMaxLodQueue` in the first place. It peaked around **46** against a default of **512**, which
means neither the barrier nor the governor ever ran at all. Before changing either number, look at
what your own machine actually does -- **`/csclient status` reports the renderer queue depth**, which
is the number both settings are measured against.

If you do turn it on, the value must sit below `throttleMaxLodQueue` or the barrier releases the
instant it engages; it is clamped rather than refused, and the clamp is logged.

---

### `lodIndexBudgetMb` -- read this one if your players use large render distances

**Default 2048 MB. `0` means no limit.** *(new in 3.16.0; before that it was the same
2 GB, compiled in and not changeable.)*

This is the ceiling on how much LOD a server will offer a client in one answer. Chunksmith
lists the regions in range nearest-first and stops once it has named 2 GB of them.

**The budget does not scale with the client's render distance, so it binds at the same
distance every time.** That is the thing to understand about it:

| Distant Horizons radius | Regions in range | Roughly | Fits in 2 GB? |
|---|---|---|---|
| 4096 | ~289 | ~1.5 GB | **Yes** -- never caps |
| 8192 | ~800 | ~4.1 GB | **No** -- caps at ~395 regions |

At radius 8192 with the default, terrain past that ring **never arrives** for a player who
is standing still. Travelling does bring new terrain in, because the list is measured from
the player -- but a player at their base is not travelling, and for them the far half of
what they asked to draw simply is not there.

**So: if your players run large render distances, raise this or set it to `0`.**

```
/cs set lodIndexBudgetMb 8192      # enough for radius 8192
/cs set lodIndexBudgetMb 0         # no limit; serve whatever is in range
```

It is a **bandwidth control, not a safety limit.** Nothing on the server needs it: the
index message has its own separate cap on region count, the backchannel serves over HTTP
at the client's own pace, and the in-band fallback sends fixed 24 KB slices four per tick
rather than a total. Setting it to 0 does not put the server at risk; it puts more data on
your transfer bill, and more on the player's disk.

It is also, by design, **the only limit on how much LOD a client stores**. There is no
client-side disk cap -- the server admin sets the ceiling. At the default a client
accumulates about 2 GB per dimension per server. At `0` and radius 8192, about 4 GB.

**When it binds, the log now says so honestly** -- once per player per ten minutes, naming
which cap stopped the list and whether travelling will help. Before 3.16.0 it claimed
travel would fix it in every case, including the case where it cannot.

### The backchannel: port, bind address, and advertised host

Three separate questions, three separate keys. All of them rebind and re-advertise to
connected players immediately -- no restart.

**`lodBackchannelPort`** -- which port to listen on. `0` derives `game port + 1`, which is
right on a machine you control and wrong on a managed host that hands out a fixed set of
ports. Set it to a port your host actually gave you.

**`lodBackchannelBindAddress`** -- which interface to listen on. Empty means "whatever the
game bound". If your host sets `server-ip` to `127.0.0.1`, which is normal behind a proxy,
the backchannel lands on loopback where no player can reach it -- and the only symptom is
everyone quietly falling back to the slow in-band channel. Set `0.0.0.0` to listen
everywhere.

**`lodBackchannelHost`** -- what to *tell clients*. Empty means each client reuses the
address it connected to, which is usually the best possible answer: it demonstrably
reaches your server from where that player is sitting. It is wrong in one shape -- when
the backchannel lives at a different address from the game port. Then name it here.

Binding to `0.0.0.0` does not remove the need for the third one. The socket then listens
everywhere, and the client still has to be told where to look.

### `0.0.0.0` belongs in one of these keys and not the other

`0.0.0.0` (and IPv6 `::`) means **every interface on this machine**.

- In **`lodBackchannelBindAddress`** that is exactly right, and often what you want behind a
  proxy: listen everywhere.
- In **`lodBackchannelHost`** it is meaningless and is **refused**. A client told to connect
  to `0.0.0.0` has been told nothing. If you want each client to use the address it already
  connected on, leave the key **empty** -- that is what empty means. A wildcard is not a
  shorthand for it.

### What these keys accept

| | |
|---|---|
| Accepted | `lod.example.net`, `my-server.example.net`, `192.168.1.10`, `[::1]`, `2001:db8::1` |
| Accepted | **underscores** -- `myserver_minecraft.example.com`, `_minecraft._tcp.example.com` |
| Accepted | a trailing dot on a fully-qualified name -- `example.com.` |
| Accepted | a name starting with a digit -- `1host.example.com` |
| Refused | an impossible address -- `256.1.1.1`, `1.1.1.999` |
| Refused | a dotted number that is not an address -- `1.2.3`, `1.2.3.4.5` |
| Refused | a leading-zero octet -- `010.1.1.1` (octal to some resolvers, decimal to others) |
| Refused | a name ending in digits -- `example.123` (reserved so a name is never mistaken for an address) |
| Refused | a URL or a port -- `http://lod.example.net`, `lod.example.net:25566` |

**Underscores** are not legal in a strict hostname, but DNS allows them and real hosts use
them, so Chunksmith takes the name and resolves it for you rather than refusing it. The log
says when it has done so. Before 3.17.0 such a name was rejected outright -- the key silently
reset to empty and LOD downloads failed with no fallback (mod_support #26).

**Quote an IPv6 address when you use `/cs set`.** Minecraft's command parser reads an unquoted
argument as a bare word and stops at the first colon, so `/cs set lodBackchannelHost 2001:db8::1`
fails with *"Expected whitespace to end one argument"* before Chunksmith ever sees it. Wrap it:

```
/cs set lodBackchannelHost "2001:db8::1"
/cs set lodBackchannelBindAddress "::"
```

Editing `config.json` by hand needs no quoting -- this is a command-line rule, not a value rule.

**A refused value is refused, not silently corrected.** `/cs set` tells you it would not take
it and changes nothing. If you edit the config file by hand instead, a bad value reads back as
empty -- so the key you meant to set is visibly still unset when you go looking, rather than
holding an address that can never work.

Set either address key to `none` to clear it.
