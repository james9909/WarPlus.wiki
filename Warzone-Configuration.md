The config settings for a specific warzone can be found in `warzone-<warzone name>.yml`.
The only parts of a warzone config that should be changed manually are `classes`, `settings`, `team-settings`,  `teams`, and the `effects` setting for monuments.

## classes
List of enabled classes. If empty, this defaults to all classes defined in `classes.yml`.

## settings
The overall settings for a warzone.
- `block-heads: <true|false>`: If `true`, players are given wool blocks as helmets, corresponding to their team color.
- `can-break-blocks: <true|false>` (boolean): If `true`, players can break blocks.
- `class-cmd: <command to run>`: The command to run when changing classes (shifting in spawn)
- `death-messages: <true|false>`: If `true`, death messages will be broadcast to warzone players.
- `enabled: <true|false>`: If `true`, the warzone can be joined.
- `max-health: <number>`: The number of half-hearts that players will spawn with.
- `min-teams: <number>`: The minimum number of teams with enough players for the warzone to start.
- `item-drops: <true|false>`: If `true`, players can drop items.
- `monument-heal: <number>`: The number of half-hearts that players will gain when near a monument.
- `monument-heal-chance: <number>`: A number between 0 and 1 inclusive. This determines the probability of getting a heal when moving around a monument.
- `monument-heal-radius: <number>`: The radius (in blocks) for a monument to heal.
- `monument-heal-cooldown: <number>`: Maximum interval in seconds between successive player heals.
- `monument-timer-interval: <number>`: The number of ticks that each monument should check for heals.
- `remove-entities-on-reset: <true|false>`: If `true`, all entities within a warzone will be removed upon resetting.
- `reset-on-empty: <true|false>`: If `true`, the warzone will reset when all players leave it.
- `capture-point-time: <number>`: Number of checks that must pass before awarding points to the controller of a capture point. Tied closely with `capture-point-timer-interval`.
- `capture-point-timer-interval: <number>`: Number of ticks between checks for capture point changes.
- `spawn-protection-radius: <number>`: The radius (in blocks) for spawn protection.
- `glow-flag-thieves: <true|false>`: If `true`, give flag thieves the `GLOWING` potion effect.
- `glow-bomb-carriers: <true|false>`: If `true`, give bomb carriers the `GLOWING` potion effect.
- `record-stats: <true|false>`: If `true`, record stats when a warzone completes.

## team-settings
The default settings for all teams. Each of these settings can be specified per-team under the `teams` section.
- `default-class: <class name>`: The default class players will be equipped with upon joining.
- `econ-reward: <number>`: The base amount of money players will receive upon winning a warzone (if Economy is enabled). The full formula is `max(0.0, base + (base * (numPlayers - 2) / (sqrt(maxPlayers) * 2)))`.
- `lives: <number>`: The number of lives the team has.
- `hunger: <true|false>`: If `true`, players will experience hunger.
- `max-players: <number>`: The maximum number of players that can participate on this team.
- `max-score: <number>`: The score required for a team to win.
- `min-players: <number>`: The minimum number of players required for a team to become "active".
- `place-blocks: <true|false>`: If `true`, players can place blocks in the warzone.
- `spawn-style: <invisible|flat|small|large>`: Defines the type of spawn that this team will use.

## monuments
- `effects`: A comma-separated list of potion effects in the format `<name>:<level>:<duration>` where `duration` is in ticks. If not specified, `duration` will be set to 20. Example: `regeneration:1:160,resistance:2:160`.

A complete Warzone config file may look like this:
```yaml
info:
  world: flat
  p1: flat:0.0,0.0,0.0
  p2: flat:100.0,100.0,100.0
classes:
- class1
- class2
settings:
  enabled: true
  min-teams: 1
team-settings:
  lives: 20
  min-players: 1
  max-players: 20
teams:
  navy:
    settings:
      lives: 30
      spawn-style: small
    spawns:
    - flat:50.0,50.0,50.0,0.0,0.0
    classes:
    - class3
    - class4
  red:
    settings:
      lives: 5
      spawn-style: large
    spawns:
    - flat:25.0,25.0,25.0,0.0,0.0
objectives:
  flags:
    locations:
    - origin: flat:60.0,50.0,40.0,0.0,0.0
      team: navy
    - origin: flat:40.0,50.0,60.0,0.0,0.0
      team: navy
  monuments:
    locations:
    - name: Monument1
      origin: flat:10.0,11.0,12.0,0.0,0.0
      effects: regeneration:1:160,resistance:2:160
portals:
  Portal1:
    origin: flat:0.0,0.0,0.0,0.0,0.0
```