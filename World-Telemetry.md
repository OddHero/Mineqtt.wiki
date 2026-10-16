The MineQTT Bridge device reports the world to Home Assistant: its time, weather, load and players. It also publishes
player events and can show a line of text from Home Assistant in the chat. What is published about players depends on
their consent ([Privacy and Presence](Privacy-and-Presence)).

## Bridge telemetry

The telemetry is published retained on `<baseTopic>/<bridgeId>/bridge`.

| Field | Content | Home Assistant entity |
|---|---|---|
| `players_online` | How many players are online | *Players online* |
| `dropped_inbound`, `dropped_outbound` | Messages the bridge dropped | Dropped-message counters (disabled by default) |
| `players` | Names of the players online who share their presence, sorted | Attribute `players` of *Players online* |
| `tps` | Ticks per second | *TPS* (diagnostic) |
| `mspt` | Milliseconds per tick | *MSPT* (diagnostic, disabled by default) |
| `time_of_day` | Game time in 15-minute steps, e.g. `19:00` | *Time of day* |
| `day` | The world's day | *Day* |
| `is_day` | Whether it is day (06:00 to 18:00 game time) | *Is day* |
| `weather` | `clear`, `rain` or `thunder` | *Weather* |

- `players_online`, `dropped_inbound` and `dropped_outbound` are always published.
- All other fields are published only while `telemetry.enabled` is on
  ([Configuration](Configuration#world-telemetry)). With it off, the six world entities read unknown.

### How often it updates

- MineQTT samples the world every second.
- A change of the players, of day and night or of the weather goes out within about 2 s.
- Anything else goes out at most every `telemetry.intervalSeconds`.
- TPS is published only when it moved by 0.5, MSPT only when it moved by 1 ms.

### Notes

- TPS and MSPT are vanilla's rolling average.
- TPS reads 0 while the game is frozen.
- A dedicated server paused while empty samples nothing (TPS keeps its last value) until it ticks again
  ([Dedicated servers pause when empty](Home-Assistant#dedicated-servers-pause-when-empty)).

## Player events

Player events go to `…/bridge/event`, never retained. Home Assistant shows them on the bridge's *Player event* entity.

| Event | Payload | Published for |
|---|---|---|
| Join | `{"event_type":"join"}` | Every player. The `player` field (their name) only for a player who shares their presence. |
| Leave | `{"event_type":"leave"}` | Every player. The `player` field only for a player who shares their presence. |
| Death | `{"event_type":"death","player":"Steve","cause":"death.attack.fall"}` | Only players who share their presence. `cause` is the cause's translation key. |
| Advancement | Announced advancements | Only players who share their presence. |

Rate limits:

- At most one join and one leave per player every 5 s.
- At most 10 events a second for the bridge.
- The excess counts in `dropped_outbound`.

## Broadcast text

Broadcast text shows a line of plain text from Home Assistant in every player's chat, behind `[MQTT]`. It is off by
default.

### Turning it on

- Set `telemetry.allowBroadcast` to `true` ([Configuration](Configuration#world-telemetry)). Fabric reads this key at
  start only.
- Home Assistant then gets a *Broadcast* text entity on the bridge.

### Sending a message

Send the text with the *Broadcast* entity, or publish it from any client that may publish to
`<base>/<bridge>/bridge/request/broadcast`.

### What is shown

- The text is never a command or a JSON component.
- At most 1 KiB of strict UTF-8 is accepted.
- Formatting codes (`§`), control characters and bidi characters are removed, and whitespace is collapsed.
- The text is cut to 256 characters.
- Three texts are shown at once, then one a second.
- A retained request is ignored.
- Each shown text is logged with its topic.

### The answer

MineQTT answers on `bridge/response/broadcast`:

- `{"status":"ok"}`, or
- `{"status":"error","error":…}` with one of these errors: `broadcast disabled`, `rate limited`,
  `message over 1024 bytes`, `message is not UTF-8`, `empty message`.

### The Home Assistant entity

- A text of at most 255 characters (Home Assistant's own limit), in the configuration category, without a state.
- It exists only while `telemetry.allowBroadcast` is on. Turning the key off removes it, also when Home Assistant was
  offline then.

> **Warning:** Restrict `<base>/+/bridge/request/#` in the broker ACL to the clients that should send broadcasts
> ([Broker Setup](Broker-Setup)).

## Example dashboard

[`docs/dashboards/mineqtt-world.yaml`](https://github.com/OddHero/Mineqtt/blob/main/docs/dashboards/mineqtt-world.yaml)
is a Home Assistant dashboard of the world. It shows whether the server is online, TPS, players and their names, time
of day, day and night, weather, the load over the last hours and the player events. It uses only entities MineQTT
creates.

To add it:

1. Open the file and replace `world_` with your world's name. Its entity ids are those of a world named `world`, and
   the bridge device is named after the world, so a world *Survival* has `sensor.survival_tps`.
2. *MSPT* is disabled by default. Enable it in Home Assistant before you add the dashboard.
3. Create a dashboard: Settings → Dashboards → Add dashboard → New dashboard from scratch.
4. Open its raw configuration editor and paste the file.
