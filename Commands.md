# Commands

The mod adds a `/exphardcore` command with several subcommands. Where `[player <player>]` appears, omitting it targets the command executor themselves; providing it targets the specified player (some subcommands require operator permission to use on another player).

- [exphardcore enabled](#exphardcore-enabled)
- [exphardcore name](#exphardcore-name)
- [exphardcore info](#exphardcore-info)
- [exphardcore history](#exphardcore-history)
- [exphardcore loadout](#exphardcore-loadout)
- [exphardcore quirk](#exphardcore-quirk)
- [exphardcore team](#exphardcore-team)

> **Note on `/spawnpoint`:** In Expedition Mode, the `/spawnpoint` command is disabled

---

## exphardcore enabled

Toggle or query [Expedition Mode](Features#expedition-mode). Requires op

```
/exphardcore enabled on
/exphardcore enabled off
/exphardcore enabled status
/exphardcore enabled           -- same as status
```

---

## exphardcore name

Set the character name for a player's current life. By default this can only be done through the logbook UI, but ops can set it at any time via this command.

```
/exphardcore name <name>
/exphardcore name player <player> <name>
```

Players can only change their own name if `allowChangingName` is enabled in the config; otherwise only ops can. Setting another player's name requires op

---

## exphardcore info

Show the current character's name + assorted info

```
/exphardcore info
```

---

## exphardcore history

Show the full list of a player's past characters and their spawn coordinates. Coordinates are clickable for tp

```
/exphardcore history
/exphardcore history player <player>
```

Viewing another player's history requires op

---

## exphardcore loadout

Give a random starting loadout to a player like as on respawn. Requires op

```
/exphardcore loadout
/exphardcore loadout player <player>
```

---

## exphardcore quirk

Inspect or manage a player's current life quirk. Requires op for everything except viewing your own quirk.

```
/exphardcore quirk                         -- show your own quirk
/exphardcore quirk player <player>         -- show another player's quirk

/exphardcore quirk set <quirk_id>
/exphardcore quirk set <quirk_id> player <player>

/exphardcore quirk clear
/exphardcore quirk clear player <player>

/exphardcore quirk reroll
/exphardcore quirk reroll player <player>
```

`<quirk_id>` is a resource location (like `exphardcore:slow`). The argument supports tab completion showing all loaded quirks.

---

## exphardcore team

Manage multiplayer [teams](Features#multiplayer-teams). Only available when `enableTeams` is on in the config.

```
/exphardcore team invite <player>    -- invite a player to your team (you become main)
/exphardcore team accept             -- accept a pending team invite
/exphardcore team decline            -- decline a pending team invite
/exphardcore team leave              -- leave your current team (secondary only)
/exphardcore team disband            -- disband the team (main player only)
/exphardcore team info               -- show your current team status
```
