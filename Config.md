# Config

The mod also has config ingame via Modmenu / Neoforge. They also have tooltips there

---

## Main

| Option | Default | Description |
|---|---|---|
| `allowChangingName` | `false` | If enabled, players can change their own character name via `/exphardcore name` after the initial logbook setup. Operators can always change names regardless of this setting. |
| `preventLogbookDrop` | `true` | Prevents the Expeditioner's Logbook from being dropped, thrown, or destroyed while it belongs to the active character. |
| `replacePlayerModel` | `true` | Assigns a random custom player model to each new character. |
| `enableLifeQuirks` | `true` | Assigns a random life quirk to each new character. |

---

## Respawn

Controls the [random respawn](Features#random-respawn) algorithm.

| Option | Default | Description |
|---|---|---|
| `respawnRadiusMin` | `500` | Minimum distance (in blocks) from the center where a respawn can be placed. |
| `respawnRadiusMax` | `5000` | Maximum distance from the center. |
| `respawnCenter` | `WORLD_ORIGIN` | The origin point for the respawn radius. See values below. |
| `respawnDistribution` | `UNIFORM` | How distance within the radius is distributed. See values below. |
| `respawnDistributionMidpoint` | `-1` | Distance from center where respawns cluster when using `MIDPOINT_MORE_LIKELY`. `-1` uses the midpoint between min and max automatically. |
| `minDistanceFromLastRespawn` | `1000` | Minimum distance from the player's previous respawn point. Not used when `respawnCenter` is `LAST_RESPAWN_POINT`. |
| `avoidOceans` | `true` | Skips positions that land in ocean biomes. The algorithm retries up to 20 times. |

**`respawnCenter` values:**

| Value | Description |
|---|---|
| `WORLD_ORIGIN` | World spawn point (0, 0 by default). |
| `STRONGHOLD` | Randomly picks from the 3 nearest strongholds to the player. |
| `LAST_RESPAWN_POINT` | Each new respawn is relative to the previous one, creating a traveling pattern. |

**`respawnDistribution` values:**

| Value | Description |
|---|---|
| `UNIFORM` | Equal probability at any distance within the radius. |
| `NEARER_MORE_LIKELY` | Weighted toward the inner edge of the radius. |
| `FURTHER_MORE_LIKELY` | Weighted toward the outer edge of the radius. |
| `MIDPOINT_MORE_LIKELY` | Gaussian distribution centered on `respawnDistributionMidpoint`. |

---

## Multiplayer

| Option | Default | Description |
|---|---|---|
| `enableTeams` | `false` | Enables the team system. Secondary players respawn near their team's main player instead of using the random respawn algorithm. |
| `teammateRespawnRadiusMin` | `64` | Minimum radius (in blocks) around the main player where secondary teammates can respawn. |
| `teammateRespawnRadiusMax` | `128` | Maximum radius for teammate respawns. |
