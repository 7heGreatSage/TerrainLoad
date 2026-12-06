# SightChunks (Minecraft 1.21.11 - Fabric)

SightChunks prevents Minecraft from generating and loading chunks behind you when you are not looking at them. It keeps a safety radius under your feet and along your movement path, and loads distant chunks only when they enter your physical field of view—helping smooth out terrain generation spikes while exploring.

## How It Works

- **Line-of-Sight Chunk Filtering**: Intercepts `ServerChunkLoadingManager.sendWatchPackets` with a custom `SightChunkFilter` so chunks outside your view cone are not ticketed, generated, or sent to the client.
- **Under-Foot & Movement Safety**: Always keeps a configurable `safetyRadius` (default `1` chunk = 3x3 chunks around you) plus a movement-direction buffer loaded so blocks under your feet and immediate surroundings are always solid.
- **Head-Rotation Tracking**: Tracks player yaw/pitch changes on server ticks and updates watched chunks as soon as you turn your head, even while standing still.
- **Unload Grace Period**: Recently viewed chunks remain loaded for a short grace period (default `4` seconds) when you look away so glancing around does not cause chunk flicker.

## Building the Mod

Requirements:
- **Java 21** (JDK 21)
- **Gradle 9.2.1** (or use `./gradlew` if you generate the Gradle wrapper)

1. Unzip `sightchunks-1.21.11-fabric.zip`.
2. Open a terminal in the extracted folder and run:
   ```bash
   gradle wrapper
   ./gradlew build
   ```
   *(If you already have Gradle 9.2.1 installed globally, you can simply run `gradle build`.)*
3. Copy `build/libs/sightchunks-1.0.0.jar` into your `.minecraft/mods` folder alongside **Fabric Loader 0.18.4+** and **Fabric API 0.141.7+1.21.11**.

## Configuration & Commands

Config file: `config/sightchunks.json`
- `enabled` (`true`): Enable or disable SightChunks.
- `safetyRadius` (`1`): Chunk radius always kept loaded around the player (`1` = 3x3 chunks).
- `horizontalFovDegrees` (`110.0`): Horizontal view cone width in degrees.
- `verticalFovDegrees` (`95.0`): Vertical view cone width in degrees.
- `gracePeriodTicks` (`80`): Ticks (`20` = 1s) to keep chunks loaded after looking away.
- `movementPredictionChunks` (`1`): Extra chunk buffer in your movement direction.
- `rotationThresholdDegrees` (`5.0`): Minimum head turn before refreshing chunks.
- `updateIntervalTicks` (`2`): How often (in ticks) player sight is checked.

In-game commands:
- `/sightchunks status` — View current settings
- `/sightchunks toggle` — Enable/disable live
- `/sightchunks fov <degrees>` — Change horizontal view cone (`30`–`360`)
- `/sightchunks radius <chunks>` — Change under-foot safety radius (`0`–`4`)
- `/sightchunks grace <seconds>` — Change unload grace period (`0`–`60`)
- `/sightchunks reload` — Reload `config/sightchunks.json`
