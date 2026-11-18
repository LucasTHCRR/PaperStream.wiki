# Installation

1. Stop the server and make a backup, as before any server update.
2. Replace your `server.jar` (or `paper.jar`) with the PaperStream jar for your Minecraft version.
3. Start the server.

On the first start PaperStream writes `paperstream.yml` next to `server.properties`. Your Paper, Spigot and Bukkit configs stay as they are.

## Java

| Minecraft | Java |
|---|---|
| 26.3 | 25 or newer |
| 26.2 | 25 or newer |
| 26.1 | 25 or newer |
| 1.21.11 | 21 or newer |

If the server does not start and the log shows `UnsupportedClassVersionError`, the Java version is too old.

## Faster startup with Java 25

Java 25 can record which classes the server loads and reuse that on the next start. On a 4 core test machine the start went from about 11 to about 8.3 seconds, roughly 25% faster. Nothing in the server changes, it is only a Java option.

**Pterodactyl egg:** already on. The first start records the cache (`paperstream.aot`, about 160 MB), every start after that uses it. It is recorded again after a PaperStream or Java update or when you change the JVM flags. Turn it off with the variable `Java startup cache` = 0.

**Your own start script:** record once, then use it:

```
java -XX:AOTCacheOutput=paperstream.aot -jar server.jar --nogui
java -XX:AOTCache=paperstream.aot -jar server.jar --nogui
```

The first line records while the server runs and writes the cache when it stops. After updating PaperStream or Java, delete `paperstream.aot` and record again. A cache that does not fit is ignored with a warning, the server still starts. Java 21 (Minecraft 1.21.11) does not support this.

## First steps

- Small server with 2 to 4 cores? Run `/paperstream profile performance`, see [[Profiles]].
- Coming from Paper? Run `/paperstream migrate` once, see [[Migrating from Paper]].
- After the start, PaperStream prints a short plugin check. It lists plugins that failed to start and plugins that do the same job as a PaperStream feature.

## Going back to Paper

Stop the server and put the Paper jar back. Region files written by PaperStream use LZ4 compression, which Paper and vanilla read as well. `paperstream.yml` is simply ignored by Paper.
