# Commands

There are two command trees, and **which one you can use depends on where you are**. Get this right
first; most confusion about Chunksmith's commands is really confusion about this.

| | What it controls | Needs op? | Where it runs |
|---|---|---|---|
| **`/cs`** | Pre-generation, trimming, every server setting, and the server's LOD store | **Yes** | The **server** |
| **`/csclient`** | Your own LOD client -- what your renderer gets | No | **Your own game** |

Aliases for `/cs`: `/chunksmith`, `/chunky`, `/cy`.

> **Changed in 4.0.0.** The commands are grouped by **who can run them and where they execute**,
> not by subsystem. `/cslod` is gone. If you are coming from 3.x, jump to
> [What moved in 4.0.0](#what-moved-in-400).

## Which of these are yours to use

**Single-player.** Both. Your game *is* the server -- Minecraft runs an integrated server inside your
client -- so `/cs` works exactly as it would on a dedicated server, and you are automatically op.
This is the case the rest of this wiki assumes unless it says otherwise.

**You run a multiplayer server.** Both, but in different places. `/cs` belongs to the server: type it
in the server console, or in-game as an op. `/csclient` is a *client* command and does not exist on
the server console at all -- it only exists in the game of a player who has Chunksmith installed.

**You play on someone else's server.** Only `/csclient`. Pre-generation is the server operator's job
and `/cs` will not be available to you. What you *can* do is manage your own LOD download -- see what
your client has, check whether your renderer was detected, and re-inject if your renderer lost its
data. That is what `/csclient` is for.

> **A common misread:** `/csclient` is not "the multiplayer version of `/cs`". It is a different
> thing entirely -- `/cs` drives generation on a server, `/csclient` drives what your own client does
> with LOD data it has been given. In single-player you use both, on your own machine, for different
> jobs.

---

## `/cs` -- selecting an area

Chunksmith generates a **shape**, centred somewhere, out to a **radius**. Build the selection up,
then start it.

Distances (centre, radius, corners, horizon) are in **blocks**. Add a letter for another unit: `c` chunks (16 blocks),
`r` regions (512 blocks) or `k` thousands of blocks, so `/cs radius 100c` is 1600 blocks.

| Command | What it does |
|---|---|
| `/cs world <world>` | Which world to work in |
| `/cs center <x> <z>` | Set the centre. `/cs spawn` centres on world spawn |
| `/cs radius <r>` / `/cs radius <x> <z>` | One value for a square or circle, two for an ellipse or rectangle |
| `/cs shape <shape>` | `square`, `circle`, `rectangle`, `ellipse`, `diamond`, `triangle`, `pentagon`, `hexagon`, `star` |
| `/cs pattern <pattern>` | Visit order -- `concentric`, `loop`, `spiral`, `region`, `csv` |
| `/cs corners <x1> <z1> <x2> <z2>` | Select by two corners instead of centre + radius |
| `/cs selection` | Show what you have selected so far |
| `/cs worldborder` | Use the world border as the selection |
| `/cs horizon <r>` / `/cs horizon off` | **LOD horizon (4.4.0).** Past this radius, chunks are generated for their LOD only and not saved -- see [How to](How-To#keep-a-huge-lod-pregen-off-the-disk). Bare `/cs horizon` shows the current value |

## `/cs` -- running a task

| Command | What it does |
|---|---|
| `/cs start` | Begin generating the current selection |
| `/cs pause` / `/cs continue` | Pause and resume |
| `/cs cancel` | Stop and discard. Asks for `/cs confirm` |
| `/cs progress` | How far along, and the current rate |
| `/cs status` | Task state plus the LOD backchannel's state |
| `/cs quiet <seconds>` | Reduce progress spam for a while |
| `/cs silent` | Toggle progress broadcasts |

## `/cs lod` -- the server's LOD store

The operator's half of LOD. This is about what the **server** holds and hands out, not about what any
one player's renderer is doing.

| Command | What it does | Useful when |
|---|---|---|
| `/cs lod status` | The server's LOD store: dimension, store path, region count and size on disk, the backchannel, how many explored chunks were added (4.6.0), and the world id | Checking that the server actually has LOD to serve, and on which port |
| `/cs lod token <player>` | Show a player's backchannel credential state | A specific player's downloads are failing |

On the Paper/Spigot plugin these work too, and status is reported **per world** rather than per
dimension -- that is the shape a Bukkit server actually has.

Output is **one value per line**, so it can be read at a glance and pasted into a bug report.

## `/cs` -- everything else

| Command | What it does |
|---|---|
| `/cs set <name> <value>` | Change any server setting -- see [Server settings](Server-Settings) |
| `/cs reload` | Re-read the config file from disk |
| `/cs trim` | Remove chunks rather than generate them -- see [How to](How-To) |
| `/cs inhabited <ticks>` | Filter by how long a chunk has been inhabited (used with trim) |
| `/cs border` | World border helpers |
| `/cs help [page]` | |
| `/cs debug` | Diagnostics |

**Every setting in the config file has a `/cs set` for it.** That is a rule the project holds itself
to, with a test that fails by name if a setting is added without one.

---

## `/csclient` -- your own client

Present in any game with Chunksmith installed, single-player or multiplayer. No op required, because
it changes nothing outside your own machine. It is a real client command, so it works even on a
server that has never heard of Chunksmith -- which is exactly when you want to ask why no LODs are
arriving.

| Command | What it does | Useful when |
|---|---|---|
| `/csclient status` | What **your** client has: which world it is keyed to, the store path, per-dimension region counts and size, transport, which renderers were detected, injection progress, the renderer queue depth, and your settings | Always the first thing to run when LOD is not appearing |
| `/csclient set <name> <value>` | Your client settings -- see [Client LOD settings](Client-LOD-Settings) | |
| `/csclient inject_voxy` | Replay the whole store into voxy now | You pregenerated before installing voxy, or your renderer lost its data |
| `/csclient inject_dh` | The Distant Horizons equivalent | Same, for DH |
| `/csclient reset` | Start over: delete this world's client store, clear the injected-region bookkeeping, and redo the handshake -- no relog | The client store is wrong or stale and you want a clean download |

`/cslod` is accepted as an alias for `/csclient` on **3.x** clients only. On 4.x it does not exist.

**In single-player, `/csclient inject_voxy` is the one to know.** Pregenerate a world with nothing but
Chunksmith installed, add voxy or Distant Horizons a month later, run it, and the LODs are there
immediately with no regeneration. The world never has to be touched again.

**In multiplayer, `/csclient status` is the diagnostic.** It answers "is the server offering me LOD,
and can I reach it" -- a different question from anything `/cs` reports, and the one you usually need.

### What `reset` cannot do

`/csclient reset` clears **Chunksmith's** copy. Distant Horizons and voxy keep their own databases,
which Chunksmith does not touch by design, so a world that was regenerated server-side may still draw
its old terrain out of the renderer's own store. The command says so when it runs. To clear that, use
the renderer's own tools.

---

## What moved in 4.0.0

`/cslod` mixed three unrelated audiences: things only an operator should run, things only your client
can answer, and a credential check. They are now split by who can run them.

| 3.x | 4.0.0 | Why |
|---|---|---|
| `/cslod status` | `/cs lod status` | It reports the **server's** store, so it belongs behind the server's permission gate |
| `/cslod token <player>` | `/cs lod token <player>` | Asks about another player -- operator territory |
| `/cslod set` | `/csclient set` | Your own client's settings |
| `/cslod inject` | `/csclient inject_voxy` | Named for its verb; now named for what it does |
| `/cslod dhpush` | `/csclient inject_dh` | Named for its target; now matches its sibling |
| -- | `/csclient status` | New. 3.x had no readout of your own client's state at all |
| -- | `/csclient reset` | New. Previously you had to disconnect and delete the directory by hand |

**Server and client must run the same major version.** 4.0.0 moved the LOD wire protocol from 2 to 4,
and a mixed 3.x/4.x pair turns LOD off in both directions -- the client will not fetch and the server
will not serve. Everything else keeps working; it is the distant terrain that stops arriving, and
both sides say so plainly. A launcher will offer 4.0.0 to anyone on 3.x, so **move the server and the
client together**.

If a 3.x client reaches a 4.x server, `/cslod` answers "update your cs client" and does nothing else.

---

## When something is not working

`/cs lod status` on the server and `/csclient status` on the client answer **different halves of the
same question**, and comparing them is faster than reading logs. The server says which port it bound,
what it advertised, and what it holds; the client says what it was told, what it actually has, and
whether it could reach the server. A mismatch between those two is the answer most of the time.

In single-player you can run both, and they still mean different things: `/cs lod status` is about
what the integrated server holds, `/csclient status` is about what your renderer has been given.

Renderer not detected at all? See [Supported renderers](Supported-Renderers).
