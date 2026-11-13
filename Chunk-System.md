# Chunk System

Paper loads, generates and saves chunks with Moonrise, the chunk system written by Spottedleaf. PaperStream keeps Moonrise on every supported version up to date and adds a few changes on top. This page explains what happens to a chunk and what PaperStream changes on the way.

## The life of a chunk

1. **Request.** A player comes close, a plugin asks for it or a pregenerator wants it. The chunk gets a ticket.
2. **Load or generate.** A worker thread reads it from the region file (`.mca`) or generates it. Chunk data on disk is stored as NBT, compressed with zlib or LZ4.
3. **Full chunk.** The main thread turns it into a full chunk: block entities, entities and ticking start.
4. **Send.** The chunk is packed and sent to the players who can see it.
5. **Unload.** Nobody needs it anymore. After a delay it is saved, if needed, and removed from memory.

## What PaperStream changes

### Moonrise up to date on every version

Paper only updates Moonrise on its newest version. Since the end of August 2026 the older versions got no Moonrise fixes. PaperStream brings them to 26.2, 26.1 and 1.21.11 (since 1.0.0-BETA):

| Change | What it does |
|---|---|
| No NBT copy on read | Reading a chunk used to copy its whole NBT tree once, just in case someone changes it. A chunk with many chests or mobs has thousands of entries, so this cost CPU and RAM for nothing. The copy is gone, with a fix for reading and writing the same chunk at the same time. |
| No section copy on unload | Chunk sections are saved directly instead of being copied first. |
| Entity chunks without the ticket lock | Entities of a chunk load without holding the lock that every ticket update needs. |
| Ticket updates lock once | Delayed ticket updates lock each area only once instead of once per ticket. |
| Broadcast list leak | Unloaded chunks leave the list of chunks that need updates sent. |
| Smaller fixes | Villager POI search radius, circular loading order around players, world border collisions and more. |

All of these come unchanged from Moonrise and Paper.

### Faster NBT reading and writing

26.3 reads and writes NBT with a faster implementation from Moonrise. PaperStream brings it to 26.2 as well, together with the newer leafpile 1.3.2 library it needs. Tested in both directions: worlds written by the old code read the same with the new one and the other way round (chests, books, signs, armor stands, villagers, command storage). This is in the next PaperStream version for 26.2. 26.1 and 1.21.11 follow once they are moved to leafpile 1.3.

### LZ4 region files

New chunks are written with LZ4 instead of zlib (`chunks.region-compression: lz4`). LZ4 compresses less but unpacks much faster, so loading saved chunks costs less CPU. The world gets larger: in the [benchmark](https://github.com/LucasTHCRR/PaperStream/tree/main/benchmarks/2026-11-07-paper-vs-paperstream) 100 MB instead of 75 MB for the same area.

| Value | Meaning |
|---|---|
| `lz4` | default, fast to load, larger files |
| `deflate` | zlib like Paper, smaller files |
| `none` | no compression, only for testing |
| `keep` | use `region-file-compression` from `server.properties` |

Old chunks stay readable whatever you choose. Paper and vanilla read LZ4 too, so you can switch back to Paper at any time.

### Skip saving unchanged chunks (beta)

Paper writes every chunk to disk again when it unloads or on autosave, even if a player only flew over it. With `beta.skip-unchanged-chunk-saves.enabled` (on in the profile `performance-beta`) a chunk loaded from disk is only written again when something in it really changed. After a restart with 625 loaded chunks, about 240 were written instead of 625. This saves main thread time and disk writes. It is proposed upstream as [Moonrise PR 224](https://github.com/Tuinity/Moonrise/pull/224).

### Worker threads

With `chunk-system.worker-threads: -1` in `paper-global.yml` the profile decides how many threads load and generate chunks:

| Profile | Worker threads | 6 cores |
|---|---|---|
| Paper | about a quarter of the cores | 1 |
| `low`, `medium` | all cores but two, at most 16 | 4 |
| `performance`, `performance-beta` | half of that, at least 1 | 2 |

More workers generate faster. Fewer workers leave more CPU for the main thread, which is better on servers with 2 to 4 cores. A number set in `paper-global.yml` always wins.

### Unload delay

Chunks a player left stay loaded for 30 seconds instead of 10 (`chunks.unload.delay-seconds`), so turning around does not read them from disk again. This costs RAM for a short time: in the [RAM test](https://github.com/LucasTHCRR/PaperStream/blob/main/benchmarks/2026-11-07-paper-vs-paperstream/RAM.md) 200 to 300 MB right after a fast flight, all of it freed afterwards.

### Loading order and speed

Directional loading, generation boost, the lag generation factor and worker priority are explained in [[Features]].

## Measured

Paper 26.3 against PaperStream 1.0.0-BETA, default settings, same machine. Corrected on 2026-11-13: the first flight numbers were measured the wrong way.

| | Paper | PaperStream medium |
|---|---|---|
| Fast flight through new land, chunks ready ahead of the player (of 11) | 1.1 | 10.9 |
| Fast flight through new land, ticks over 50 ms | 13.7 | 0.7 |
| Pregeneration, chunks per second | 60 | 185 |
| Fast flight through saved land, CPU | 52.5 s | 29.4 s |

Setup, all numbers including where Paper is ahead and the raw data: [benchmarks](https://github.com/LucasTHCRR/PaperStream/tree/main/benchmarks/2026-11-07-paper-vs-paperstream).
