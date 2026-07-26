# Multiplayer

When `enableTeams` is on (see [Config](Config)), players can form **teams**. Teams have one **main player** and any number of **secondary members**. Secondary players respawn within a small radius around their main player's current position rather than using the random respawn algorithm. If the main player is offline, the last recorded spawn point of their current life is used as the center instead.

> FTB Teams support is planned

### Forming a team

The main player invites others:

```
/exphardcore team invite <player>
```

The invited player accepts or declines:

```
/exphardcore team accept
/exphardcore team decline
```

### Leaving and disbanding

```
/exphardcore team leave     -- secondary leaves
/exphardcore team disband   -- main player disbands the whole team
/exphardcore team info      -- show current team
```

The teammate respawn radius is configured separately from the main respawn radius, see `teammateRespawnRadiusMin`/`Max` in [Config](Config).
