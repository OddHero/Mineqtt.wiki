Every MineQTT block that talks MQTT is a device. This page lists the topics every device uses and describes the core devices one by one. Timers, the observers, the Block Placer and the security devices have pages of their own.

## Topics

Each device publishes under `<baseTopic>/<bridgeId>/<slug>`. The slug is derived from the device name, for example `mineqtt/world_7f3a/kitchen_lamp`. The keys `baseTopic` and `bridgeId` are set in the [configuration](Configuration#topics-and-home-assistant).

| Topic | Content |
|---|---|
| `…/<slug>` | State JSON, retained |
| `…/<slug>/set` | JSON command, e.g. `{"state":"ON","brightness":128}` |
| `…/<slug>/set/<field>` | Plain value, e.g. `…/set/state` with `TOGGLE` |
| `…/<slug>/availability` | `online` / `offline`, retained |
| `…/<slug>/action` | Events |
| `…/group/<slug>` (+ `/set`) | [Groups](Wires-and-Groups#groups) |
| `…/bridge/state`, `…/bridge/info`, `…/bridge` | Bridge availability (also the last will), version info, [telemetry](World-Telemetry#bridge-telemetry) |
| `…/bridge/event` | [Player events](World-Telemetry#player-events) (join, leave; death and advancement of consenting players), never retained |
| `…/player/<slug>` | A consenting player's presence, retained; see [Privacy and Presence](Privacy-and-Presence#presence-devices) |

A player topic holds `{"presence":"ON"}`. With `telemetry.players=FULL` and the player's consent it also holds health, dimension and position.

Besides these topics a device can have a [Raw Link](Raw-Links): one extra topic that works like the item slots of MineQTT v1.

## Commands

- Commands are never retained.
- A retained message on a device's `/set` topics is ignored. A stale command left on the broker therefore cannot change a device when the server starts.
- Raw Links are different: see [Retained values at server start](Raw-Links#retained-values-at-server-start).
- The same commands also work in game with `/mineqtt devices set <device> <json>` and `/mineqtt devices action`; see [Commands](Commands#device-commands).

## Availability

- Lamps, outputs, plugs, Display Panels, Smart Locks and Signal Beacons stay `online` while their chunk is unloaded. A command is queued and applied when the chunk loads.
- Sensors, Wall Switches, timers, observers, Block Placers, Speakers and Alarm Panels go `offline` when unloaded.

## Device overview

| Device | Formerly | What it does |
|---|---|---|
| [Smart Lamp](#smart-lamp) | RGB LED Subscriber | A coloured lamp; a light in Home Assistant |
| [Redstone Output](#redstone-output) | Redstone Emitter | Emits a redstone level 0-15 |
| [Smart Plug](#smart-plug) | | Emits redstone on or off; an outlet in Home Assistant |
| [Redstone Input](#redstone-input) | Redstone Publisher | Reports the redstone signal it receives |
| [Presence Sensor](#presence-sensor) | Motion Sensor | Counts players or mobs nearby |
| [Wall Switch](#wall-switch) | Light Remote | Two buttons that send press, double press and hold events |
| [Climate Sensor](#climate-sensor) | Temperature Sensor (humidity sensors convert into it) | Reads temperature, humidity and light at its spot |
| [Display Panel](#display-panel) | | Shows up to four lines of text |
| Interval Timer, Daylight Timer, Alarm Clock, Cron Timer | Game Time Timer (now the Daylight Timer) | Fire on a schedule; see [Timers](Timers) |
| Block Observer | Block Sensor | Reports the block in front; see [Block Observer](Block-Observer-and-Placer#block-observer) |
| Block Placer | Block Emitter | Places and clears a block; see [Block Placer](Block-Observer-and-Placer#block-placer) |
| Container Observer | | Shows what a container holds; see [Container Observer](Container-and-Entity-Observer#container-observer) |
| Entity Observer | | Reports the entity in front; see [Entity Observer](Container-and-Entity-Observer#entity-observer) |
| Vibration Sensor | | Hears what a sculk sensor hears; see [Vibration Sensor](Security-Devices#vibration-sensor) |
| Speaker | | A siren and announcements; see [Speaker](Security-Devices#speaker) |
| Smart Lock | | Locks a door or a container; see [Smart Lock](Security-Devices#smart-lock) |
| Alarm Panel | | A keypad and Home Assistant's alarm panel; see [Alarm Panel](Security-Devices#alarm-panel) |
| Signal Beacon | | Colours a beacon's beam; see [Signal Beacon](Security-Devices#signal-beacon) |

How to use, open and rename devices in game is on [Using Devices](Using-Devices). The recipes are on [Crafting](Crafting).

## Smart Lamp

A coloured lamp that Home Assistant controls as a light. A right-click switches it on or off.

**State**

- `state`
- `brightness` 0-255
- `color_mode` (`rgb`/`color_temp`)
- `color` {r,g,b}
- `color_temp` and `color_temp_kelvin`, both in kelvin
- `effect` (`off`, `pulse`, `candle`)
- `light_level`
- `location`

**Commands**

- Home Assistant JSON light commands.
- `color_temp` is read as kelvin from 1000 up and as mireds below. v1 automations that send mireds keep working.
- `transition` (seconds, up to 3600) fades the block light and the colour, e.g. `{"state":"ON","brightness":200,"transition":2}`.
- `effect`: `pulse` breathes, `candle` flickers, `off` ends it.
- Plain colour names and `#rrggbb` also work on the [Raw Link](Raw-Links).

**Behaviour**

- During a transition the state shows the target at once.
- A lamp whose chunk is not loaded, or is outside the simulation distance, takes the new value without fading.
- A command without a transition ends a fade.
- On a server paused while empty, the fade waits until the server runs again.
- Effects are drawn by each player's game, so the block light stays steady.
- The lamp stands on the floor, sits on a wall or hangs from a ceiling, by the face you place it against.
- It needs something solid under the middle of its socket and pops off when that goes away.

## Redstone Output

Emits a redstone signal that MQTT or Home Assistant sets.

**State**

- `state` ON/OFF
- `power` 0-15
- `mode`
- `power_on_behaviour`
- `last_level`

**Commands**

- `{"power":7}` sets a level.
- `{"state":"ON"}` restores the last non-zero level.
- `TOGGLE`

**Behaviour**

- `mode`: `level` (analog, the default) or `switch` (any level emits 15).
- `power_on_behaviour` (`previous`/`off`/`on`) applies when the server starts.

## Smart Plug

An on/off switch that emits redstone. Home Assistant shows it as an outlet switch.

**State**

- `state` ON/OFF
- `power` 0 or 15
- `power_on_behaviour`

**Commands**

- `{"state":"ON"}`, `OFF`, `TOGGLE`.
- Any `power` above 0 switches it on.
- A right-click switches it.

**Behaviour**

- `power_on_behaviour` (`previous`/`off`/`on`) applies when the server starts.
- Its [Raw Link](Raw-Links) takes v1's plug payloads: `ON`/`OFF`, `TRUE`/`FALSE`, `1`/`0`, `TOGGLE`, or your custom on/off payloads. It takes no levels.
- Unlike v1, it never repeats its own state on its Raw Link.

## Redstone Input

Reports the redstone signal it receives.

**State**

- `powered`
- `signal` 0-15

**Behaviour**

- The state is published at most once per second.
- Short pulses are reported as `{"event_type":"pulse","signal":n}` on `…/action` at every rising edge.
- Its Raw Link carries wireless redstone, retained; see [Wireless redstone](Raw-Links#wireless-redstone).
- It can also switch a Home Assistant entity on its edges; see [Triggers](Control-from-Minecraft#triggers).

## Presence Sensor

Counts players or mobs near it.

**State**

- `occupancy`
- `count`
- `detect`
- `range`
- `clear_delay`
- `filter`

**Commands**

- `/set/detect`: `players`, `mobs` or `all`.
- `/set/range`: 1-8 blocks.
- `/set/clear_delay`: seconds.

**Behaviour**

- The count updates at once.
- Occupancy stays on for `clear_delay` after the last detection.
- Spectators are never counted.
- `filter` (the *Controls* tab's *Mobs* field) names the mobs that count: up to 8 ids such as `zombie, pig`. Empty counts every mob.
- Sensors migrated from v1 count mobs, as v1 did. The spawn eggs in their old filter slots became their filter.

## Wall Switch

A plate with two buttons. It sends events; it has no on/off state of its own.

**State**

- `location`

**Events** on `…/action`, each with the `button`:

| Event | When |
|---|---|
| `{"event_type":"press","button":"left"}` | A single click. It is told 8 ticks after the click, once no second click came. |
| `double_press` | A second click within 8 ticks |
| `hold` | The use key held for 10 ticks. Fired once; nothing happens when you let go. |

**Commands**

- A right-click presses the button it hits: left or right as you face the switch.
- `{"press_left":"PRESS"}` presses a button at once. So do `/set/press_left` with `PRESS`, the *Controls* tab's buttons and `/mineqtt devices action <switch> press_right`.

**Behaviour**

- Home Assistant shows an event entity and a device trigger per gesture and button ("left" pressed, double clicked, continuously pressed).
- Its Raw Link, if you give it one, publishes the event's name with the button (`press_left`, `double_press_right`, `hold_left`), never retained.
- Wire its `press` to a lamp, plug or output ([Link mode](Configurator#link-mode) or `/mineqtt wires`) to switch it without the broker. A wire carries both buttons' presses. See [Wires](Wires-and-Groups#wires).
- Each button can also switch a Home Assistant entity; see [Triggers](Control-from-Minecraft#triggers).

## Climate Sensor

Reads the temperature, humidity and light at its spot. Humidity Sensors from v1 convert into it ([Upgrading from v1](Upgrading-from-v1#climate-sensor)).

**State**

- `temperature` °C
- `humidity` %
- `illuminance` lx
- `biome`
- `interval`
- `raw_value`

**Commands**

- `/set/interval`: seconds between readings, 1-3600, default 10.

**Behaviour**

- It takes a reading every `interval` seconds.
- The state is published when the temperature moved by 0.2 °C, the humidity by 1 %, or anything else changed. At most once per second.
- The readings come from the spot:
  - the biome's temperature and whether it rains or snows there
  - the height
  - day and night, and rain
  - an open sky or a roof
  - heat (fire, lava, magma, campfires) and water or ice within 5 blocks
  - daylight plus block light
- Its Raw Link publishes the reading `raw_value` names (`temperature`, `humidity` or `illuminance`) at every reading, as v1 sensors did.
- The value has a decimal point whatever the server's language (`21.5`).

## Display Panel

A wall plate that shows up to four lines of text. A right-click opens its screen.

**State**

- `message` (up to 255 characters, line breaks kept)
- `level` 0-15
- `color`
- `glow`
- `size`
- `location`

**Setting the text**

- `{"message":"Washer done!"}` or `/set/message`
- its Home Assistant text entity
- a [wire](Wires-and-Groups#wires) into `message`
- its Raw Link, which follows the topic's retained value. Blank text clears it.
- mirroring a Home Assistant entity; see [What each block mirrors](Binding-Blocks#what-each-block-mirrors)

**Settings**

- `color`: the 16 dye colours, default `cyan`.
- `glow`: on by default; off draws in the block's light.
- `size`: `auto`, `large`, `medium`, `small`.

**Comparator output** (`level`)

| Text | Level |
|---|---|
| A number | A gauge: 0..15, or over the mirrored entity's range or `twin.min`/`twin.max` |
| On/off words | 15 / 0 |
| One of a mirrored entity's options | The option's index |
| Any other text | 15 |
| Nothing, `unknown` or `unavailable` | 0 |

**Behaviour**

- A point in time (a timestamp sensor's state) is worded by each player's game ("in 2 h 14 min", "07:30") and keeps moving.
