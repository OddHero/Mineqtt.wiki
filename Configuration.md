MineQTT reads one config file per game or server. This page lists every key with its default, grouped by topic.

## Config file

| Loader | File | Editing |
|---|---|---|
| Fabric | `config/mineqtt.json` | Also in game, through Mod Menu. |
| NeoForge | `config/mineqtt.toml` | The same keys. Nested keys are TOML sections, such as `[tls]`. |

- **v1 configs** are migrated on the first start. The old file is kept as `mineqtt.json.v1.bak` or `mineqtt.toml.v1.bak`. See [Upgrading from v1](Upgrading-from-v1#config).
- **When changes apply:**
  - Fabric: saving the Mod Menu screen writes the file and, on an integrated server (single player or LAN), reconnects when a connection setting changed. A hand edit of `config/mineqtt.json` is read at start, so edit it while the server is stopped.
  - NeoForge: `config/mineqtt.toml` is reloaded while the game runs. MineQTT reconnects only when a connection setting changed.
  - `/mineqtt reconnect` rebuilds the connection from the config that is currently loaded.

## Connection

| Key | Default | Meaning |
|---|---|---|
| `broker` | empty | Broker URI. Empty disables MQTT. See [Broker URI forms](#broker-uri-forms). |
| `protocol` | `5` | `5` or `3.1.1`. Use `3.1.1` for brokers without MQTT 5 (for example Mosquitto 1.x). |
| `username`, `password` | empty | Broker credentials. |
| `keepAliveSec` | 60 | MQTT keep-alive. |
| `tls.caFile` | empty | PEM file with the CA that signed the broker certificate. Empty uses the Java trust store. |
| `tls.insecureSkipVerify` | false | Skips certificate validation. For testing only; logs a warning on every connect. |

## Broker URI forms

| Form | Transport | Default port |
|---|---|---|
| `host`, `host:port`, `tcp://host:port`, `mqtt://host:port` | MQTT over TCP | 1883 |
| `ssl://host:port`, `mqtts://host:port`, `tls://host:port` | MQTT over TLS | 8883 |
| `ws://host:port/path` | MQTT over WebSocket | 80, path `/mqtt` |
| `wss://host:port/path` | MQTT over secure WebSocket | 443, path `/mqtt` |

- IPv6 literals go in brackets: `tcp://[::1]:1883`.
- Credentials, queries and fragments are not allowed in the URI. Use `username` and `password`.

## Password from the environment

When the environment variable `MINEQTT_PASSWORD` is set, it replaces the configured password. The password then need not be stored in the config file.

- It is never logged.
- It is masked in the config screens and in `/mineqtt status`.

## MQTT 3.1.1 and message size

- **Wrong protocol:** with `protocol: 5` against a broker that only speaks 3.1.1, the connection fails. `/mineqtt status` then says "if it only supports MQTT 3.1.1 set protocol: 3.1.1".
- **Size limit:** MineQTT drops inbound messages larger than 256 KiB (for the Home Assistant catalog's lists). Every other subscription takes at most 64 KiB.
- **MQTT 5** tells the broker MineQTT's maximum packet size, so the broker never sends such a message.
- **MQTT 3.1.1** cannot do that. A 3.1.1 client reads every message whole before it drops an oversized one.
- **Broker-side limit:** Mosquitto 2's `max_packet_size` (Mosquitto 1.x: `message_size_limit`) keeps oversized messages away. It applies to every client on the broker, though. Pick a value above the largest payload your other publishers send (camera snapshots, for example), or give MineQTT its own listener or broker.

## Topics and Home Assistant

| Key | Default | Meaning |
|---|---|---|
| `bridgeId` | empty | Topic level of this world, and the client id `mineqtt_<bridgeId>`. Empty generates one per world (`<world>_<4 hex>`, e.g. `world_7f3a`). |
| `baseTopic` | `mineqtt` | Root of every MineQTT topic. |
| `discoveryPrefix` | `homeassistant` | Home Assistant discovery prefix. |
| `haBirthTopic` | `homeassistant/status` | Home Assistant's birth topic; `online` there republishes everything. |
| `ha.expose` | `AUTO` | `ALL`, `OPT_IN` or `NONE`. `AUTO` means `ALL` in single player and LAN worlds and `OPT_IN` on dedicated servers. See [Which devices are discovered](Home-Assistant#which-devices-are-discovered). |

## Topic access

| Key | Default | Meaning |
|---|---|---|
| `acl.rawAllow` | `mineqtt/shared/#`, `<base>/<bridgeId>/raw/#` | Topics players may use for [Raw Links](Raw-Links#allowed-topics) and the [Configurator](Configurator#explorer)'s explorer. |
| `acl.opsBypassAllowlist` | `AUTO` | Whether operators may use topics outside `acl.rawAllow`. `AUTO` = yes in single player and LAN worlds, no on dedicated servers. |
| `acl.explorerBrokerWide` | false | Lets admins listen to the whole broker with the Configurator's explorer. |

## Limits

| Key | Default | Meaning |
|---|---|---|
| `limits.maxDevicesPerPlayer` | 0 | Maximum devices one player may own, loaded or not. 0 is unlimited. |
| `limits.maxWiresPerPlayer` | 256 | Maximum [wires](Wires-and-Groups#wires) one player may own (Configurator links and `/mineqtt wires add` of a player). 0 is unlimited. |
| `limits.maxRoomsPerPlayer` | 16 | [Rooms](Rooms) one player may own (0-512, 0 = unlimited). |

**Devices** (`limits.maxDevicesPerPlayer`):
- A player who owns as many devices cannot place another device (the action bar says why) or claim an ownerless one.
- Operators are not limited.
- Only placing and claiming are checked. Devices made by `/setblock`, `/clone` or structures are kept, and so are an owner's devices above a lowered limit.
- The timers, the observers, the Block Placer and the security devices are devices and count. The Bridge Console is no device and does not.

**Wires** (`limits.maxWiresPerPlayer`): wires made from the console or a command block count for nobody.

**Rooms** (`limits.maxRoomsPerPlayer`): operators are not limited, and a world holds at most 512 rooms.

## Home Assistant twin

These keys control the [Home Assistant twin](Mirror-Your-House).

| Key | Default | Meaning |
|---|---|---|
| `twin.statestreamBase` | `ha_statestream` | The `base_topic` of Home Assistant's `mqtt_statestream`. |
| `twin.allowedEntities` | `AUTO` | Home Assistant entities the twin may read and bind, as globs over the entity id (`*`, `?`), e.g. `light.*`. |
| `twin.haActionAllowlist` | the 15 domains of the control blueprint | Home Assistant domains Minecraft may control (`lock` and `climate` are opt-in). The control blueprint gates them again in Home Assistant. |
| `twin.maxRequestsPerSecond` | 20 | Home Assistant requests per second for the whole server (1-1000). |
| `twin.catalog` | true | Read the entity catalog of the MineQTT catalog blueprint. |
| `twin.catalogMax` | 2000 | Home Assistant entities the twin keeps at most (1-10000). |

**`twin.statestreamBase`:**
- Read-only for players and operators. Only admins (op level 3 or the `mineqtt:admin` permission) may listen there in the explorer.
- Must not overlap `discoveryPrefix`, `baseTopic` or `mineqtt/shared`. One trailing `/` is ignored.
- Empty: the twin reads nothing.

**`twin.allowedEntities`:**
- Operators do not bypass it.
- `[]` turns the twin off.
- `AUTO` alone means every entity in single player and LAN worlds, and **none on dedicated servers**. The twin starts off there; `/mineqtt status` and the log name this key.

> **Warning:** Set `twin.allowedEntities` before you open a world to LAN or share it. Every guest may then bind and control what it allows.

## World telemetry

These keys control [World Telemetry](World-Telemetry) and what is published about [players](Privacy-and-Presence).

| Key | Default | Meaning |
|---|---|---|
| `telemetry.enabled` | true | Publish the world's time, weather, day and server load on the bridge device. Off keeps only the player count and drop counters. |
| `telemetry.intervalSeconds` | 10 | At most this often (5-300 s) a telemetry change other than players, day or weather is published. |
| `telemetry.players` | `PRESENCE` | The most published about a player who consents: `OFF` (counts only), `PRESENCE` (name and a presence device) or `FULL` (also health, dimension and position). |
| `telemetry.publishPlayerNames` | true | `false` publishes counts only (no names, no presence devices), whatever players consent to. |
| `telemetry.allowBroadcast` | false | Let Home Assistant show a line of plain text in every player's chat, prefixed `[MQTT]`. Fabric reads it at start only. |
| `telemetry.maxPresenceDevices` | 64 | Presence devices at most (1-1000). Beyond it no new player gets one. |
| `telemetry.forgetAfterDays` | 90 | Days a player may stay away before their presence device and name are forgotten (0-3650, 0 = never). Their consent is kept. |

- Nothing is published about a player without their consent. See [Privacy and Presence](Privacy-and-Presence).
- `telemetry.publishPlayerNames` only narrows: `true` names nobody who has not consented.
- Broadcast text is explained in [Broadcast text](World-Telemetry#broadcast-text).

## Block Placer and Block Observer

| Key | Default | Meaning |
|---|---|---|
| `blockPlacer.enabled` | false | Lets Block Placers place and clear blocks. While it is off, a placer listens on nothing and answers every action with "disabled". |
| `blockPlacer.playersMayConfigure` | `AUTO` | Whether players who may otherwise configure a Block Placer may do so. `AUTO` = yes on integrated servers, no on dedicated servers. |
| `blockPlacer.consumeItems` | true | A placed block costs its item from the container behind the Block Placer; clearing returns it. |
| `blockPlacer.containerUnlocks` | true | While `consumeItems` is on, any block in the container behind a Block Placer may be placed, not only `#mineqtt:placeable`. The code's hard denies still hold. Off: the tag only. |
| `blockObserver.exportBlockEntityData` | false | Include the observed block's block-entity data in the Block Observer's `full` Raw Link payload. Never in Home Assistant. |

- `blockPlacer.playersMayConfigure` covers the placer's block, its Raw Link and its other settings. Operators always may. The owner may always set its access mode.
- `blockObserver.exportBlockEntityData` applies only when observer and target share a claim (or no claim mod is installed).
- Details: [Block Observer and Placer](Block-Observer-and-Placer).

## Entity Observer

| Key | Default | Meaning |
|---|---|---|
| `entityObserver.exportEntityData` | true | Include the observed entity's data in the Entity Observer's `full` Raw Link payload. Never a player's, never in Home Assistant. |

- With a claim mod, only for an entity in the observer's own claim.
- The data leaves out every UUID but the entity's own, player head profiles and book authors.
- Details: [Entity Observer payloads](Container-and-Entity-Observer#entity-observer-payloads).

## Speaker and Smart Lock

| Key | Default | Meaning |
|---|---|---|
| `speaker.allowAnnouncements` | false | Whether Speakers show announcements to players. |
| `speaker.announceInChat` | false | Announcements in the chat instead of the action bar. |
| `speaker.maxRange` | 32 | The farthest any Speaker carries its sound and its announcements, in blocks (1-48), whatever its own *Range* says. |
| `smartLock.opsBypass` | true | Operators open targets a Smart Lock keeps locked, as its owner does. |

- `speaker.allowAnnouncements` off refuses every announcement, and the Speaker's *Last result* says so. The *Announcement* entity stays in Home Assistant either way, so discovery never changes with the key.
- `smartLock.opsBypass` off: a locked target refuses an operator like anybody else the lock does not let in. Operators still break the plate and unlock it at the plate.
- Details: [Speaker](Security-Devices#speaker), [Announcements](Security-Devices#announcements) and [Smart Lock](Security-Devices#smart-lock).

## Rooms

| Key | Default | Meaning |
|---|---|---|
| `rooms.maxSize` | 128 | The longest side of a room, in blocks (8-512). |

How many rooms a player may own is `limits.maxRoomsPerPlayer` (see [Limits](#limits)). Rooms are explained on [Rooms](Rooms).

## Dedicated servers

| Key | Default | Meaning |
|---|---|---|
| `server.keepTickingWhenEmpty` | false | Dedicated servers only: never pause with nobody online, overriding `pause-when-empty-seconds`. |

- See [Dedicated servers pause when empty](Home-Assistant#dedicated-servers-pause-when-empty).
- Minecraft 1.21.1 never pauses, so the setting does nothing there.

## Keys added in 0.8.0

MineQTT 0.8.0 added the keys for world telemetry, players, the Block Placer and Block Observer, and rooms: every `telemetry.*` key, `blockPlacer.playersMayConfigure`, `blockPlacer.consumeItems`, `blockObserver.exportBlockEntityData`, `rooms.maxSize` and `limits.maxRoomsPerPlayer`.

- **Both loaders** read, check and save them. On Fabric, `telemetry.allowBroadcast` needs a server restart.
- **An existing config needs no change.** A missing key takes its default and is written on the next save.
- **NeoForge:** they are the TOML tables `[telemetry]`, `[blockObserver]` and `[rooms]`, plus two keys in `[blockPlacer]` and one in `[limits]`.
- **Fabric:** they are the **World** category of the Mod Menu screen.

## Keys added in 0.9.0

MineQTT 0.9.0 added `blockPlacer.containerUnlocks` (in `[blockPlacer]` on NeoForge, the **World** category on Fabric). An existing config gets its default, on.
- **Invalid values:** a value out of range falls back to its default, with one log line. The two player keys are the exception: an invalid `telemetry.players` counts as `OFF` and an invalid `telemetry.publishPlayerNames` as `false` (the narrowest value, with one log line) until it is fixed.

## Keys added in 0.10.0

MineQTT 0.10.0 added `entityObserver.exportEntityData` (the table `[entityObserver]` on NeoForge, the **World** category on Fabric). An existing config gets its default, on.

## Keys added in 0.11.1

MineQTT 0.11.1 added the keys of the Speaker and the Smart Lock: `speaker.allowAnnouncements`, `speaker.announceInChat`, `speaker.maxRange` and `smartLock.opsBypass`.

- **NeoForge:** they are the TOML tables `[speaker]` and `[smartLock]`.
- **Fabric:** they are in the **World** category of the Mod Menu screen.
- **An existing config needs no change.** Each key takes its default: announcements off, a range of 32 blocks, operators passing locks.
