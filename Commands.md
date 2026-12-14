Every MineQTT command starts with `/mineqtt`. This page lists them all, grouped by topic, with the permission each one
needs.

## Permissions

**Who may run what:**

- Every command needs op level 2, with these exceptions:
  - `/mineqtt publish` needs op level 3.
  - `devices expose`: a player with the `mineqtt:ha.expose` permission may use it on devices they may configure.
  - `privacy` and `rooms` are open to every player.
- `/mineqtt` itself is open to every player, and each subcommand checks its own permission. So a player without op
  sees and completes only `privacy` and `rooms` (and `devices expose` with `mineqtt:ha.expose`).
- `/mineqtt status` answers a player without op "Incorrect argument for command" (0.7.0 said "Unknown or incomplete
  command").

**Quotes** around a name are dropped: `rename lamp "Living Room"` names it `Living Room`.

**`<device>`** is a device's slug, e.g. `kitchen_lamp`.

**Permission nodes:**

| Permission | What it allows |
|---|---|
| `mineqtt:ha.expose` | `/mineqtt devices expose` on devices you may configure (see [Exposing a device](Home-Assistant#exposing-a-device)) |
| `mineqtt:twin.bind` | Binding a device to a Home Assistant entity (see [Twin permissions](#twin-permissions)) |
| `mineqtt:twin.control` | Turning a bound device's control on (see [Twin permissions](#twin-permissions)) |
| `mineqtt:rooms.admin` | Making [rooms](Rooms) that apply to every device inside them, not only to the maker's own. Operators of level 2 have it too |
| `mineqtt:admin` | Counts as an admin, like op level 3: e.g. listening in the explorer to `twin.statestreamBase` ([Home Assistant twin](Configuration#home-assistant-twin)) and to other players' `player/` topics ([Player topics in the explorer](Privacy-and-Presence#player-topics-in-the-explorer)) |

## Twin permissions

`mineqtt:twin.bind` binds a device to a Home Assistant entity. `mineqtt:twin.control` turns its control on (see
[Mirror Your House](Mirror-Your-House)).

| World | Who has both |
|---|---|
| Single player and LAN worlds | Everyone (every player on an integrated server) |
| Dedicated servers | Ops (level 2) and holders of the permission |

> **Warning:** A world opened to LAN (or shared through a tunnel mod such as e4mc) gives **every guest both
> permissions**. A guest can bind the blocks they place to any entity `twin.allowedEntities` lets through (every one
> with `AUTO`), or to an MQTT device preset, and can switch what Home Assistant labels *MineQTT control*. Set
> `twin.allowedEntities`, and label only what guests may switch, **before** you share a world.

A binding is also judged for the device's owner. An ownerless device cannot be bound until it is claimed. The check
runs again at every load and config reload.

## General commands

| Command | What it does |
|---|---|
| `/mineqtt status` | Shows the connection, broker, protocol, device counts, wires and their messages, Home Assistant mode, dropped messages, and the telemetry line (interval, what is shared about players, broadcast) |
| `/mineqtt reconnect` | Rebuilds the connection from the current config |
| `/mineqtt discovery republish` | Republishes Home Assistant discovery |
| `/mineqtt discovery clear [--bridge <oldId>]` | Clears Home Assistant discovery; `--bridge <oldId>` clears that of an old bridge id |
| `/mineqtt publish "<topic>" <payload>` | Publishes a message, checked against the ACL. Needs op level 3 |

## Device commands

| Command | What it does |
|---|---|
| `/mineqtt devices list` | Lists the devices, without those in [instance levels](Copies-and-Instances#instance-levels) |
| `/mineqtt devices list instances` | Lists the devices, with those in instance levels |
| `/mineqtt devices info <device>` | Shows one device, e.g. its fault, why its Raw Link is refused, how many legacy items it holds, its twin health (`Twin:`), its level and the device it is a [copy](Copies-and-Instances) of |
| `/mineqtt devices rename <device> <name>` | Renames a device |
| `/mineqtt devices remove <device>` | Forgets a device without breaking its block |
| `/mineqtt devices prune` | Forgets the devices whose block is gone |
| `/mineqtt devices set <device> <json>` | Commands a device like its `…/set` topic, e.g. `set kitchen_lamp {"state":"ON"}`. An unloaded lamp or output queues it |
| `/mineqtt devices setting <device> <key> <value>` | Changes a setting, as the device screen does; see [Device settings](#device-settings) |
| `/mineqtt devices action <device> <action> [value]` | Performs an action the device declares, e.g. `action garage_door state TOGGLE`, `action porch_timer trigger`, `action wool_placer place` |
| `/mineqtt devices expose <device> on` | Shows a device to Home Assistant |
| `/mineqtt devices expose <device> off` | Hides it |
| `/mineqtt devices expose <device> default` | Follows `ha.expose` again |
| `/mineqtt devices access <device> private\|claim\|public` | Sets who besides the owner and operators may use and configure a loaded device ([Access tab](Using-Devices#access-tab)) |
| `/mineqtt devices claim <device>` | Makes you the owner of a loaded device that has none (run it as a player) |
| `/mineqtt devices retry <device>` or `retry <x y z>` | Attaches a faulted device again: one whose setup failed (`status` and `devices info` show it) |
| `/mineqtt devices eject <device>` | Drops the items a loaded device's old configuration slots held, where it stands (`devices info` lists how many) |

The `bind` and `raw` subcommands are in [Twin commands](#twin-commands) and [Raw Link commands](#raw-link-commands).

A Redstone Input forgotten with `remove`, or with `prune` after its block vanished while its chunk was unloaded, leaves
its last level on its Raw Link topic; see [Wireless redstone](Raw-Links#wireless-redstone).

## Device settings

`/mineqtt devices setting <device> <key> <value>` changes a setting, as the device screen does. Out-of-range values
are refused.

**Keys on every device type:**

- The type's settings, e.g. `mode`, `range`, …
- Its other writable fields, as the *Controls* tab sets them, e.g. `power 7` or
  `light {"state":"ON","brightness":128}`.
- `name`, `expose`, `access`.
- The [Raw Link](Raw-Links): `raw.channel`, `raw.private`, `raw.topic`, `raw.retain`, `raw.qos`, `raw.on`, `raw.off`.

**Home Assistant twin keys, per device type:**

| Device | Twin keys |
|---|---|
| Smart Lamp, Smart Plug | `twin.entity`, `twin.device`, `twin.preset`, `twin.unavailable`, `twin.control`, `twin.resume` |
| Redstone Output | `twin.entity`, `twin.device`, `twin.preset`, `twin.path`, `twin.invert`, `twin.min`, `twin.max`, `twin.unavailable`, `twin.control`, `twin.resume` |
| Display Panel | `twin.entity`, `twin.device`, `twin.preset`, `twin.path`, `twin.min`, `twin.max`, `twin.decimals`, `twin.unavailable` |
| Redstone Input | `twin.target`, `twin.resume` |
| Wall Switch | `twin.left`, `twin.right`, `twin.resume` |

Values of the keys whose form is fixed:

| Key | Value |
|---|---|
| `twin.device` | `"<preset> <name>"` |
| `twin.unavailable` | `hold` or `off` |
| `twin.control` | `true` or `false` |
| `twin.resume` | `press` |

What each twin key does: [Binding Blocks](Binding-Blocks#what-each-block-mirrors),
[Control from Minecraft](Control-from-Minecraft) and [MQTT Device Presets](MQTT-Device-Presets).

## Raw Link commands

`/mineqtt devices raw <device> …` edits the device's [Raw Link](Raw-Links#setting-a-raw-link):

| Subcommand | What it does |
|---|---|
| `channel <name>` | A channel. It resolves like a v1 item or paper topic: `mineqtt/shared/<name>` unless allowed as written (see [Item and paper names](Raw-Links#item-and-paper-names)) |
| `private <name>` | A private channel, in the owner's own subtree |
| `topic <topic>` | A topic, used as typed when the ACL allows it for you and for the device's owner |
| `none` | No Raw Link |
| `retain on\|off` | The retain switch |
| `qos 0\|1` | The QoS |
| `scope level\|global` | In a level that keeps its Raw Links to itself: the level's own topic (`level`, the default) or the plain one every level shares (`global`); see [One topic for every copy](Copies-and-Instances#one-topic-for-every-copy) |
| `on <payload>` | The on payload; `""` clears it |
| `off <payload>` | The off payload; `""` clears it |

## Group and wire commands

**Groups** ([Groups](Wires-and-Groups#groups)):

| Command | What it does |
|---|---|
| `/mineqtt group create <name>` | Creates a group |
| `/mineqtt group add <group> <device>` | Adds a device to a group |
| `/mineqtt group remove <group> <device>` | Takes a device out of a group |
| `/mineqtt group remove <group>` | Deletes the group; its members become devices of their own again |
| `/mineqtt group rename <group> <name>` | Renames a group and moves its topics to the new slug |
| `/mineqtt group expose-members <group> on\|off` | `on` lets Home Assistant discover the members beside the group, each as its own exposure allows |
| `/mineqtt group list` | Lists the groups |

**Wires** ([Wires](Wires-and-Groups#wires)):

| Command | What it does |
|---|---|
| `/mineqtt wires list [<device> \| group.<group>]` | Lists the wires, or those of one device or group, with the ids `remove` takes |
| `/mineqtt wires add <from> <to> [follow\|invert\|pulse_toggle]` | Wires a device's port to another device's or a group's port, e.g. `add garage_input.powered group.porch_lamps.state` |
| `/mineqtt wires remove <id>` | Removes a wire, by its id or enough of its start |

- A wire works on the server alone, without the broker. An unloaded lamp or output gets its value when its chunk
  loads.
- Without a mapping a wire follows (an event toggles).
- A following or inverted wire sets its target to the source's current value when it is made.
- A player's wires count against `limits.maxWiresPerPlayer`; the console's do not.

## Twin commands

**Binding** ([Binding Blocks](Binding-Blocks)):

| Command | What it does |
|---|---|
| `/mineqtt devices bind <device> <entity>` | Mirrors a Home Assistant entity on a device (Smart Lamp, Redstone Output, Smart Plug, Display Panel) |
| `/mineqtt devices bind <device> none` | Unbinds it |
| `/mineqtt devices bind <device> resume` | Ends the pause of its control after too many requests ([Control paused](Control-from-Minecraft#control-paused)) |
| `/mineqtt devices bind <device> target <target> <entity>` | Sets what a Redstone Input (`target`) or a Wall Switch button (`left`, `right`) switches ([Triggers](Control-from-Minecraft#triggers)) |
| `/mineqtt devices bind <device> target <target> none` | Removes that target |
| `/mineqtt devices bind <device> preset <preset> <name>` | Mirrors an MQTT device through a preset instead ([MQTT Device Presets](MQTT-Device-Presets)) |

- The entity must be in `twin.allowedEntities` and, while the catalog blueprint runs, labelled in Home Assistant.
- A preset's topics must pass the ACL.

**The twin itself:**

| Command | What it does |
|---|---|
| `/mineqtt twin status` | What the twin reads, the catalog, and how its bound devices are doing (requests, answers, pauses) |
| `/mineqtt twin entities [query]` | The entities you may bind: up to 40, searched by name, id or area |
| `/mineqtt twin show <entity>` | One entity as the twin knows it, and the devices mirroring it |
| `/mineqtt twin ping` | Asks the control blueprint to answer: `pong`, or no answer within 5 s |
| `/mineqtt twin refresh` | Asks Home Assistant for a fresh entity catalog (`bridge/ha_sync`) |

See also [Twin Troubleshooting](Twin-Troubleshooting).

## Room commands

Every player may use the room commands ([Rooms](Rooms)).

| Command | What it does |
|---|---|
| `/mineqtt rooms list` | Lists the rooms |
| `/mineqtt rooms info <room>` | Shows one room |
| `/mineqtt rooms create <name> <from> <to> [for-all]` | Makes a room from two corners |
| `/mineqtt rooms rename <room> <name>` | Renames a room |
| `/mineqtt rooms resize <room> <from> <to>` | Gives a room new corners |
| `/mineqtt rooms remove <room>` | Removes a room |
| `/mineqtt rooms switch <room> on\|off` | Switches your lamps, plugs and outputs in the room |

- `<room>` is a name (your own room first), or `"#<8 hex>"` from `list` when several rooms share the name.
- A name with spaces needs quotes before the corners, e.g. `create "Living Room" 0 64 0 5 67 5`.
- `for-all` (operators and `mineqtt:rooms.admin`) makes a room for every device inside. From the console or RCON
  every room is one for everyone.
- `switch` switches at most 64 devices, once a second. It does not work in adventure mode, and timers stay armed or
  disarmed. From the console it switches every such device in the room. The reply counts them:
  "Kitchen: 2 switched on, 1 already on".

## Privacy and player commands

| Command | Who | What it does |
|---|---|---|
| `/mineqtt privacy` | Every player | Tells you what is published about you |
| `/mineqtt privacy share on` | Every player | Shares your presence |
| `/mineqtt privacy share full` | Every player | Shares everything the server shares |
| `/mineqtt privacy share off` | Every player | Shares nothing |
| `/mineqtt players list` | Op level 2 | Lists the players with a stored privacy choice, and their presence devices |
| `/mineqtt players forget <player>` | Op level 2 | Removes a player's name and presence device, and keeps their choice |

`<player>` is a stored name in any case, a UUID or an online player. See
[Privacy and Presence](Privacy-and-Presence).
