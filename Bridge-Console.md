The Bridge Console (formerly the Terminal; same block and item) shows the state of the world's MQTT bridge in the
game. It is no device and no Home Assistant device.

## Opening it

- Right-click the Bridge Console to open the bridge's screen.
- In a land claim, only the players the claim trusts open it.
- The screen follows the bridge every second.
- Players who may not build see it read-only, without its actions and without its device and group lists (see
  [Adventure mode](Using-Devices#adventure-mode)).

## Bridge tab

The *Bridge* tab shows:

- **MQTT:** whether MQTT is connected, and the protocol. On hover: the broker, with credentials masked.
- **Topics:** the bridge's topics.
- **Home Assistant:** whether Home Assistant's birth or last will was heard.
- **Server:** whether the server ticks or is paused for being empty (see
  [Dedicated servers pause when empty](Home-Assistant#dedicated-servers-pause-when-empty)).
- **Traffic:** the messages the bridge dropped, and the wires. On hover: what they delivered and dropped.
- **World:** TPS, the game time and the weather. On hover: MSPT, the day and the telemetry line. A warning shows below
  15 TPS.
- **Players:** how many are online. An operator also reads the names of up to 16 players who share their name.

The telemetry line also appears in `/mineqtt status`. It reads like this:

```
Telemetry: every 10 s · players: presence by consent (2 sharing) · broadcast off
```

See [Bridge telemetry](World-Telemetry#bridge-telemetry) and [Privacy and Presence](Privacy-and-Presence).

## Devices tab

The *Devices* tab lists the devices you may configure. An operator sees all of them.

- Faulted devices and devices with a problem come first.
- Each row shows how the device runs: online, no broker, unloaded, faulted, unknown type.
- On hover: its type, its place, and its fault or [Raw Link](Raw-Links) problem.

## Groups tab

The *Groups* tab lists the [groups](Wires-and-Groups#groups) whose every device you may configure.

## Operator actions

Only an operator sees the console's actions. Everyone else sees "Read only".

| Button | Runs, as that operator |
|---|---|
| *Reconnect* | `/mineqtt reconnect` |
| *Republish* | `/mineqtt discovery republish` |
| *Prune* | `/mineqtt devices prune` |

See [General commands](Commands#general-commands) and [Device commands](Commands#device-commands).
