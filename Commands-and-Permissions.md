# Commands and Permissions

All commands need `paperstream.command` (ops by default).

| Command | What it does |
|---|---|
| `/paperstream info` | TPS, MSPT, RAM and what PaperStream is doing right now (throttled redstone chunks, item piles, lag protection) |
| `/paperstream mspt` | milliseconds per tick for each world |
| `/paperstream lag [world] [count]` | chunks with the most entities and ticking block entities (hoppers, furnaces, ...), with coordinates, to find laggy farms |
| `/paperstream report` | show what a server report would contain, nothing is sent |
| `/paperstream report send` | send the report to reports.paperstream.dev, returns a private link and a delete key, see [[Features#reports]] |
| `/paperstream pregen <world> <radius in chunks> [x z]` | generate chunks ahead of time, pauses while the server lags |
| `/paperstream pregen stop` / `status` | stop or show a running pregeneration |
| `/paperstream reload` | reload `paperstream.yml` |
| `/paperstream reload properties` | apply `server.properties` live: motd, max players, whitelist, difficulty, view and simulation distance, pvp, spawn protection, idle timeout. Settings that need a restart are listed. |
| `/paperstream profile [name]` | show or switch the profile, see [[Profiles]] |
| `/paperstream migrate` | compare your configs with the recommendations, see [[Migrating from Paper]] |
| `/paperstream migrate apply confirm` | take the recommendations over |
| `/paperstream pair <proxy-address> <code>` | pair with PaperProxy, only with `proxy.link: true` |
| `/paperstream proxy [reset]` | show or remove the proxy pairing |

| Permission | Default | For |
|---|---|---|
| `paperstream.command` | op | all `/paperstream` commands |
| `paperstream.notify.redstone` | op | message when a redstone clock gets slowed down |
