MineQTT publishes nothing that names a player until that player agrees. This page explains the choice, what each
choice publishes, and the presence devices that sharing players get in Home Assistant.

## The rule

- Nothing that names a player is published until that player chooses.
- The one exception is the host of a single player or LAN world. The host shares their presence until they say
  otherwise, and they get a note in chat.
- LAN guests and every player on a dedicated server share nothing until they choose.

The server's config can only narrow what players choose ([Configuration](Configuration#world-telemetry)):

| Setting | What a consenting player shares at most |
|---|---|
| `telemetry.players=OFF` | Nothing: no player is shared at all. |
| `telemetry.players=PRESENCE` (default) | Presence only. |
| `telemetry.players=FULL` | Presence, plus health, dimension and position. |
| `telemetry.publishPlayerNames=false` | Counts only, whatever `telemetry.players` says. |

## The first-join prompt

A player who never chose is asked once, at their first join, when all of these hold:

- the server shares players,
- MQTT is set up,
- `ha.expose` is not `NONE`.

The prompt has clickable *[Share presence]* and *[Don't share]* buttons, plus *[Share all]* when the server is in
`FULL`. The buttons run the commands in [Choosing what you share](#choosing-what-you-share).

## Choosing what you share

Every player can use these commands ([Commands](Commands#privacy-and-player-commands)):

| Command | Effect |
|---|---|
| `/mineqtt privacy` | Tells you what is published about you and offers the choices again. |
| `/mineqtt privacy share on` | Shares your presence. |
| `/mineqtt privacy share full` | Shares everything the server shares. On a `PRESENCE` server it says it shares presence only; a wider mode later honours your choice. |
| `/mineqtt privacy share off` | Shares nothing. |

The *You* row of the Configurator's explorer offers the same choices
([Explorer Devices tab](Configurator#explorer-devices-tab)).

Operators manage the stored choices:

- `/mineqtt players list` lists the stored choices.
- `/mineqtt players forget <player>` removes a player's name and presence device. The choice stays.

## What sharing publishes

For a sharing player:

- Their name appears in the bridge's `players` attribute ([Bridge telemetry](World-Telemetry#bridge-telemetry)).
- Their joins and leaves on *Player event* carry their name ([Player events](World-Telemetry#player-events)).
- Their deaths and advancements are published.
- They get a [presence device](#presence-devices).
- With [full sharing](#full-sharing), also their health, dimension and position, and their name at an
  [Entity Observer](Container-and-Entity-Observer#players-in-front).

## Presence devices

Each sharing player is a Home Assistant device *Player <name>* (model *MineQTT Player*) under the bridge.

### The presence sensor

The presence sensor reads `…/player/<slug>`:

- `{"presence":"ON"}` while the player is online.
- `OFF` after they quit or the server stops.
- `OFF` at the next connect after a crash.

### Names and ids

- The slug (`player_steve`) stays when the player renames. The device's name follows the new name.
- The device id is salted per world (`mineqtt_player_<32 hex>`) and never shows the Mojang UUID.

### Discovery

- A presence device is discovered under `OPT_IN` too, since the player's consent is the opt-in.
- `ha.expose=NONE` removes the discovery and keeps the state topic.

### When it goes away

- At `share off`.
- At `players forget`.
- After `telemetry.forgetAfterDays` days away. These are UTC days, checked at start and every 20 minutes, and never
  for a player who is online.
- For every player, when the server stops sharing players (`telemetry.players=OFF` or `publishPlayerNames=false`).
  The choices are kept.

### Limit

Beyond `telemetry.maxPresenceDevices`, no new player gets a device. None is taken from another player, and the
operators online are told once.

## Full sharing

Full sharing needs `telemetry.players=FULL` on the server and `share full` from the player. The presence device then
also has three sensors:

| Sensor | Value |
|---|---|
| *Health* | Rounded to 0.5 points (a quarter of a heart). |
| *Dimension* | The player's dimension. |
| *Position* | `x, y, z`, with `x`, `y` and `z` as attributes. |

How they update:

- They are sampled every second.
- A dimension change is published at once.
- Anything else is published at most every 5 s, and only after 4 blocks of movement or a change of half a heart.
- At most 20 such updates a second for the whole server.
- Nothing of it is kept after the player quits.

An [Entity Observer](Container-and-Entity-Observer#players-in-front) names a fully sharing player who stands in front
of it. A name at a fixed spot tells where the player is, so it takes full sharing, as a position does.

`share on`, or a server narrowed to `PRESENCE`, removes the three sensors and keeps the device.

## What devices tell about players

Some devices see players. They report them without their consent only as a count or a kind, never by name:

- **Entity Observer:** counts a player in front and shows them as `minecraft:player`. Their name only with full
  sharing; never their health, distance, details, position or entity data
  ([Players in front](Container-and-Entity-Observer#players-in-front)).
- **Presence Sensor:** counts players nearby ([Presence Sensor](Devices#presence-sensor)).
- **Vibration Sensor:** a player's vibration is anonymous. Its `source` is `player`, never their name, UUID, position
  or distance ([Vibration Sensor](Security-Devices#vibration-sensor)).
- **Smart Lock:** an *Attempt* says how and on what, never who ([Smart Lock](Security-Devices#smart-lock)).
- **Alarm Panel:** *Trigger source* is the kind of device that triggered it, e.g. `Vibration Sensor`, never a player.
  Its events never carry the code or who ([Alarm Panel](Security-Devices#alarm-panel)).
- **Speaker:** an announcement's *Last result* never says who saw it or how many did
  ([Announcements](Security-Devices#announcements)).

## Player topics in the explorer

A player's own `player/` topic shows in the Configurator's *Traffic* tab ([Explorer](Configurator#explorer)) only to:

- that player,
- admins (op level 3 or `mineqtt:admin`).

Other players never see it.
