What each release brought, and what comes next. The full list of changes per release is in [`CHANGELOG.md`](https://github.com/OddHero/Mineqtt/blob/main/CHANGELOG.md).

## 0.6.0

- Connect to an MQTT broker over TCP, TLS or WebSockets, MQTT 5 or 3.1.1, with username/password authentication. MQTT stays disabled until a broker is configured.
- [Home Assistant](Home-Assistant) discovery: the bridge device, Smart Lamp (effects and transitions), Redstone Output, Redstone Input, Presence Sensor, Smart Plug, Climate Sensor, Wall Switch (event entity and device triggers) and groups.
  - Devices that are gone are removed from Home Assistant after the next connect (ghost cleanup).
  - v1 lamps keep their entities.
- Generated device screens (General, Controls, Advanced, Access, Diagnostics), name tags, and the [Configurator](Configurator) with Configure at range, Link, Group and Copy-Paste.
- [Wires](Wires-and-Groups#wires) between devices on the server, working without the broker; [groups](Wires-and-Groups#groups) that Home Assistant sees as one device.
- Retained wireless redstone, item and paper topics in the shared `mineqtt/shared/…` namespace, and private topics.
- MQTT keeps working while an empty dedicated server is paused, with an opt-in to keep it ticking.
- Topic allowlist, owners and access modes per device, device and wire limits per player, and a server-side guard on every client packet.
- [Bridge Console](Bridge-Console): the bridge's connection, counters, devices and groups in game, with reconnect, republish and prune for operators.
- Survival recipes for every block behind one Network Chip, unlocked through the recipe book ([Crafting](Crafting)).
- Portable topic explorer: listen and publish with the Configurator.

## 0.7.0: the Home Assistant twin

- Mirror Home Assistant entities on the Smart Lamp, Redstone Output (switch and gauge), Smart Plug and Display Panel. They are read through `mqtt_statestream` and the MineQTT catalog blueprint, and labels in Home Assistant decide what Minecraft sees ([Mirror Your House](Mirror-Your-House)).
- Switch them back through the MineQTT control blueprint (label, domain, action and data-key gates, logbook), with loop protection by cause, rates, and a pause for loops through delayed redstone ([Control from Minecraft](Control-from-Minecraft)).
- The Redstone Input and the Wall Switch's buttons as Home Assistant triggers.
- The Display Panel: four lines of text from Home Assistant, wires or a raw topic, with a comparator output.
- The Home Assistant tab, the searchable entity picker and the Configurator's Bind mode ([Binding Blocks](Binding-Blocks)).
- MQTT devices without Home Assistant (zigbee2mqtt, Tasmota, Shelly, ESPHome, any topic) through datapack presets ([MQTT Device Presets](MQTT-Device-Presets)).
- Twin permissions, an allowlist of entities that is empty on dedicated servers by default, and binding details only for players who may configure a block.
- Smart Lamps on walls and ceilings; adventure-mode players only use MineQTT blocks.

## 0.8.0: the world twin

- The four [timers](Timers) as devices with Home Assistant entities, a next-fire timestamp and the Cron Timer's Schedule tab, and as flow triggers that switch lamps without the broker.
- [World telemetry](World-Telemetry) on the bridge device (TPS, MSPT, time of day, day, day or night, weather, players), player events and an optional broadcast text into the chat, never a command.
- Per-player consent (`/mineqtt privacy`, a one-time prompt, the explorer's You row) and presence devices for players who share ([Privacy and Presence](Privacy-and-Presence)).
- [Rooms](Rooms) that put devices into Home Assistant areas, in Home Assistant's own spelling, with the Configurator's Room mode.
- The [Block Observer and a Block Placer](Block-Observer-and-Placer) limited to a tag of safe blocks, with claims, rates and no NBT.
- A device-centric Configurator explorer: your devices by room, Use, Locate and Open from afar, and a room's All on and All off.
- An example Home Assistant dashboard of the world.

## 0.9.0: every Minecraft version

- One jar per loader for every Minecraft release from 1.21 to 1.21.11 and from 26.1.2 to 26.3 ([Supported versions](Home#supported-versions)).
- The Block Placer builds whatever is in the container behind it, chosen from Home Assistant ([Choosing from the container](Block-Observer-and-Placer#choosing-from-the-container)).

## 0.10.0: the Container Observer and the Entity Observer

- The [Container Observer](Container-and-Entity-Observer#container-observer): how full a chest, barrel, furnace or any other container is, and what it holds, by item id.
- The [Entity Observer](Container-and-Entity-Observer#entity-observer): the entity in front, with its type, name, health and details, and its raw data on the Raw Link without foreign UUIDs. Players only by consent.

## 0.11.1: security

- The [Vibration Sensor](Security-Devices#vibration-sensor): what a sculk sensor hears, by kind, with players anonymous.
- The [Speaker](Security-Devices#speaker): a siren with five tones, and announcements to the players nearby.
- The [Smart Lock](Security-Devices#smart-lock) on doors, trapdoors, fence gates and containers, also against hoppers.
- The [Alarm Panel](Security-Devices#alarm-panel): a keypad and Home Assistant's alarm panel, with a hashed code and a lockout after wrong codes.
- The [Signal Beacon](Security-Devices#signal-beacon), which colours a beacon's beam.
- A guide, [Secure Your Base](Secure-Your-Base), and an example security dashboard.
- The [Entity Observer](Container-and-Entity-Observer#entity-observer) watches an area with its spread, and subscriptions stay in place on brokers with an ACL.

## 0.12.0: copies keep their wiring

- Copied devices keep the wires between them, on every Minecraft version ([Copies and Instances](Copies-and-Instances)).
- In levels that a mod copies while the server runs, every copy keeps its Raw Links to itself, its devices are named after the copy and stay out of Home Assistant, and nothing is left behind when the copy is deleted.

## Planned

- Hardening, localisation and a documentation site.
- Flows, like Node-RED made of blocks: logic blocks, data cables and a Flow Terminal.
