MineQTT blocks appear in Home Assistant as devices through MQTT discovery. This page covers what you need, what
appears, how to choose which devices Home Assistant sees, and what happens while a dedicated server is empty.

## Requirements

- **Home Assistant 2025.2 or newer.**
- The MQTT integration, connected to the same broker as MineQTT ([Broker Setup](Broker-Setup)).
- MineQTT uses device-based discovery and the colour temperature options in kelvin that 2025.2 introduced.
- Tested with 2025.2.5 and 2026.10.0.

> **Note:** Home Assistant 2025.1 still creates the entities, but it reads the lamp's colour temperature as mireds.
> Colour temperatures then show nonsense values.

## What appears in Home Assistant

### The bridge device

- One **MineQTT Bridge** device per world, named after the world.
- Its entities: a connectivity sensor, version, device count, players online, the world's TPS, time of day, day,
  whether it is day, the weather, a *Player event* entity and a *Republish* button.
- Disabled by default: MSPT and the dropped-message counters.
- With `telemetry.allowBroadcast` on: a *Broadcast* text entity.
- What each entity reports: [World Telemetry](World-Telemetry).

### Block devices

- One device per exposed MineQTT block, linked to the bridge.
- The main entity is named after the device: a lamp named "Kitchen Lamp" becomes `light.kitchen_lamp`.
- Home Assistant 2026.10 puts the area first when it creates a device in an area: the lamp "Smart Lamp 724a" in a room
  *Living Room* became `light.living_room_smart_lamp_724a`. 2025.2 does not.
- Renaming the device keeps the entity and its history.
- A device inside a [room](Rooms) suggests the room as its area.
- A block that mirrors a Home Assistant entity keeps only a disabled diagnostic *Binding* entity while it is bound.
  See [What Home Assistant sees](Binding-Blocks#what-home-assistant-sees).

### Player devices

- A *Player <name>* device under the bridge for each player who shares their presence. See
  [Privacy and Presence](Privacy-and-Presence).

### Restarts and outages

- When the server stops or crashes, all device entities become unavailable and the bridge's connectivity sensor turns
  off.
- When Home Assistant restarts, MineQTT republishes everything within a few seconds. No server restart is needed.

## Which devices are discovered

The config key `ha.expose` decides which devices Home Assistant discovers. Its default, `AUTO`, means `ALL` in single
player and LAN worlds and `OPT_IN` on dedicated servers ([Configuration](Configuration#topics-and-home-assistant)).

| Mode | Default on | What Home Assistant discovers |
|---|---|---|
| `ALL` | Single player and LAN worlds | Every device. |
| `OPT_IN` | Dedicated servers | Only devices that an operator (op level 2) or a holder of `mineqtt:ha.expose` exposed. Lamps migrated from v1 stay exposed. |
| `NONE` | – | Nothing. Existing discovery is removed. |

- With `OPT_IN`, a group is discovered only while one of its devices is exposed, or when it was made from a v1 topic.
- Presence devices follow the player's consent instead; see
  [Presence devices](Privacy-and-Presence#presence-devices).

## Exposing a device

| Command | Effect |
|---|---|
| `/mineqtt devices expose <device> on` | Shows the device to Home Assistant. |
| `/mineqtt devices expose <device> off` | Hides it again and removes its discovery. |
| `/mineqtt devices expose <device> default` | Follows `ha.expose` again. |

- The command also works while the device's chunk is unloaded.
- Operators may use it, and so may players with the `mineqtt:ha.expose` permission on devices they may configure
  ([Commands](Commands#permissions)).
- A device in a [group](Wires-and-Groups#groups) is hidden while the group hides its members. Change that with the
  group page's *Members* button ([The group page](Wires-and-Groups#the-group-page)) or
  `/mineqtt group expose-members`.

> **Note:** Hiding a device clears its discovery once. Home Assistant then publishes its own clear for each entity it
> removed and logs `No device components to cleanup for mineqtt_…` once per entity (two for a lamp: the light and its
> location). The warning is harmless.

## Removed devices

Devices that are gone do not linger in Home Assistant:

- For five seconds after every connect, MineQTT reads the retained device configs under the discovery prefix.
- It clears each config that names this world's bridge but no device or group the world knows, such as a device whose
  placement a crash undid.
- It also clears each presence device that no player of the world has any more.
- Home Assistant then removes them.

Limits of the cleanup:

- Configs of other worlds' bridges and of other integrations are never touched.
- Configs over 16 KiB are skipped.
- The cleanup is off while the device registry cannot be saved (a newer MineQTT wrote it), since the registry may then
  lack devices that exist.

## Dedicated servers pause when empty

Since Minecraft 1.21.2, a dedicated server stops ticking after `pause-when-empty-seconds` (default 60) without players.
Minecraft 1.21.1 never pauses.

### What keeps working

MineQTT keeps handling MQTT between the paused ticks:

- Home Assistant commands and wireless redstone still switch lamps, Redstone Outputs and other devices.
- States and discovery are still published.
- Devices placed or loaded by commands attach.
- `/mineqtt status` shows `Server: paused (empty): MQTT handled between ticks` and the `pause-when-empty-seconds`
  value.

### What waits for a player

Block changes and their immediate neighbour updates happen at once. These wait until a player joins:

- scheduled ticks (repeaters, comparators, observers, pistons)
- light updates
- block entity tickers (sensors, slot edits)
- [timers](Timers)
- the bridge's [telemetry](World-Telemetry)

### Keeping the server ticking

Only when such contraptions must keep running with nobody online, set `server.keepTickingWhenEmpty` to `true` in the
MineQTT config ([Configuration](Configuration#dedicated-servers)), or set `pause-when-empty-seconds=0` in
`server.properties`.

With the MineQTT opt-in:

- `server.properties` stays as it is.
- The server log says at startup that it overrides `pause-when-empty-seconds`.
- `/mineqtt status` shows
  `Server: ticking, never pauses (server.keepTickingWhenEmpty overrides pause-when-empty-seconds=60)`.

> **Note:** A server that never pauses runs a full tick, 20 times a second, while nobody plays.
