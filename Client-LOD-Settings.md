# Client LOD settings

File: **`config/chunksmith-lod.properties`**, on the player's machine, written with
defaults and comments the first time you join a Chunksmith server.

This file only exists on a **client**. A dedicated server never touches it, and there is no server
setting that corresponds to any of these -- they are yours, not the operator's.

They apply in **single-player and multiplayer**, for different reasons. In single-player the client
half is what hands your own renderer its data; in multiplayer it also governs the download from the
server. See [Commands](Commands#csclient----your-own-client) for which commands are yours to use where.

Every setting here is also reachable with **`/csclient set <name> <value>`**, which applies the
value to the running game and saves the file. `/csclient status` shows them all in force.

---

## `sync-interval-seconds`

**Default `300`. Minimum `30`.**

How often the client asks the server "has your LOD store changed?", in seconds.

The check itself is tiny -- 22 bytes out, 34 bytes back, and it opens no file on either
side. A full region index is only pulled when the answer is yes.

What this setting is *for* is the player who joins, walks to their base, and stays there.
Chunksmith normally asks for new terrain when you have travelled half a region; a player
who does not travel would otherwise never pick up terrain from a pregen that is still
running behind them. This poll is what extends their horizon without a relog.

From 4.5.0 the server does not wait to be asked: while a pregen is filling its store, it sends
connected players that same "has it changed?" answer itself, at most about once a minute, and
their client fetches only the difference. This works for any 4.x client -- only the server needs
4.5.0. The poll is now the backstop, so there is rarely a reason to lower it.

The 30-second floor is enforced **in code**, not in the file: a smaller number in the file
is clamped on read, and the log says so. One poll is one directory listing plus one stat
per in-range region, so at 30 seconds a hundred clients cost the server roughly three of
those per second. Below that, the sync starts becoming the problem it exists to solve.

## `reinject-on-join`

**Default `false`.**

Send every LOD region to your renderer again on the next join.

Chunksmith remembers which regions it has already handed to voxy or Distant Horizons, so
joining a world does not re-send terrain the renderer already has. That record is normally
correct. It is wrong in exactly one case: **you emptied the renderer's own database**.
voxy's storage and Distant Horizons' sqlite belong to them, and nothing Chunksmith can read
says "this was reset" -- so our record honestly describes data that is gone, and we skip it
forever.

Set this true, join once, set it back. `/csclient set reinject-on-join true` does it without
leaving the game. Deleting the `.injected` files next to your LOD store has the same effect.

Anything that is not literally `true` is read as false, so a misspelling cannot quietly
turn a one-shot recovery switch into permanent behaviour.

## `max-disk-mb`

**Default `0`, which means no cap.** Added in 4.0.0.

The most LOD Chunksmith will keep on disk for one world, in megabytes.

Until 4.0.0 there was no client-side limit at all. How much a client wrote was decided entirely by
the **server's** index budget -- a number you cannot see, are never told, and have no say in. An
operator who raises it, or sets it to unlimited, raises it for everyone who connects. This setting is
your own ceiling, independent of theirs.

Nearest terrain is kept first, so what you give up is the far edge of the horizon rather than the
ground around you.

**Declining regions does not cost you a permanent re-download loop.** That is the part that makes a
cap workable at all. The summary the client and server compare is an XOR aggregate, which is its own
inverse, so the regions you declined fold back out of the server's number exactly and your client
settles at "I have everything I intend to have" instead of believing it is out of sync forever.

`/csclient status` reports the size actually on disk, so you can see the ceiling working.
