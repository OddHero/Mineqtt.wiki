Control real devices from inside your Minecraft world. With MineQTT you switch real devices with redstone, show sensor values on a fancy 7-segment redstone display, or connect redstone contraptions wirelessly.

Maybe you want to know whether your virtual nuclear reactor is about to blow up. With MineQTT you could trigger a real airhorn or siren to wake you up before it is too late.

## What MineQTT does

- **MineQTT blocks are real smart-home devices.** Home Assistant discovers each placed block as its own device: Smart Lamp, Redstone Output, Redstone Input, Smart Plug, Presence Sensor, Climate Sensor, Wall Switch, Display Panel, timer, Block Observer, Block Placer, Container Observer, Entity Observer, and the security devices: Vibration Sensor, Speaker, Smart Lock, Alarm Panel and Signal Beacon. They sit under one **MineQTT Bridge** device for the world.
- **The bridge reports the world.** It publishes the world's time, weather and load and, for players who agree to it, who is online. See [World Telemetry](World-Telemetry) and [Privacy and Presence](Privacy-and-Presence).
- **[Rooms](Rooms) put devices into Home Assistant areas.**
- **Wires work without the broker.** You can wire devices to each other on the server, so local contraptions keep working without the broker. A Daylight Timer switches the lamps at sunset with no automation at all. See [Wires and Groups](Wires-and-Groups).
- **Blocks can [mirror your house](Mirror-Your-House).** A lamp follows the real kitchen light, a Display Panel shows the outdoor temperature, and a pressure plate switches the real hallway light.

What changed in each release is in the [changelog](https://github.com/OddHero/Mineqtt/blob/main/CHANGELOG.md).

## Signals between worlds

MineQTT also gives you wireless redstone between several servers that are connected to the same MQTT broker. You can send signals from single player worlds to online servers and back. See [Raw Links](Raw-Links#wireless-redstone).

## Supported versions

MineQTT is built for **Fabric** and **NeoForge** on Minecraft 1.21.1, 1.21.3, 1.21.4, 1.21.5, 1.21.8, 1.21.10, 1.21.11, 26.1.2, 26.2 and 26.3.

- There is one jar per loader and version: `MineQTT-<loader>-<mod version>+<minecraft>.jar`.
- A jar also runs on the patch releases next to its version that share its code:

  | Jar for | Also runs on |
  |---|---|
  | 1.21.1 | 1.21 |
  | 1.21.3 | 1.21.2 |
  | 1.21.8 | 1.21.6, 1.21.7 |
  | 1.21.10 | 1.21.9 |

  So every release from 1.21 to 1.21.11 and from 26.1.2 to 26.3 is covered.
- **Fabric** needs Fabric API and Architectury API. **NeoForge** needs Architectury API.

Where a feature depends on the game version, this wiki says so. For example, an empty dedicated server pauses only from 1.21.2 on (see [Dedicated servers pause when empty](Home-Assistant#dedicated-servers-pause-when-empty)).

## Before you start: security

MineQTT connects to a separate MQTT broker that you configure.

> **Warning:** Do not use a public MQTT broker. Anyone on it can trigger your redstone, send unfiltered data to your server or world, and read the signals you send.

- Use a self-hosted broker with a password and an ACL. [Broker Setup](Broker-Setup) has a ready Mosquitto example.
- MQTT stays disabled until you configure a broker.

## Documentation

New here? Start with [Getting Started](Getting-Started).

**Start**
- [Getting Started](Getting-Started): install MineQTT, connect a broker and switch your first device.
- [Configuration](Configuration): every config key and its default.
- [Broker Setup](Broker-Setup): a private broker, a Mosquitto ACL and retained messages.

**Blocks and tools**
- [Devices](Devices): device topics, and each device's state and commands.
- [Timers](Timers): the Interval Timer, Daylight Timer, Alarm Clock and Cron Timer.
- [Block Observer and Placer](Block-Observer-and-Placer): watch a block, or place and clear blocks.
- [Container and Entity Observer](Container-and-Entity-Observer): what a container holds, and the entity in front.
- [Security Devices](Security-Devices): the Vibration Sensor, Speaker, Smart Lock, Alarm Panel and Signal Beacon.
- [Secure Your Base](Secure-Your-Base): an alarm system for your base, step by step, with Home Assistant.
- [Using Devices](Using-Devices): right-click, name tags, device screens, access modes and adventure mode.
- [Configurator](Configurator): the handheld tool, its modes and its explorer.
- [Raw Links](Raw-Links): v1-style topics and wireless redstone.
- [Wires and Groups](Wires-and-Groups): link devices on the server, and switch several devices as one.
- [Copies and Instances](Copies-and-Instances): what a copied build keeps, and levels that are copied while the server runs.
- [Bridge Console](Bridge-Console): the bridge's state, devices and groups in game.
- [Crafting](Crafting): the recipes behind the Network Chip.

**Home Assistant**
- [Home Assistant](Home-Assistant): requirements, discovery and exposing devices.
- [World Telemetry](World-Telemetry): time, weather, load, player events and broadcast text.
- [Privacy and Presence](Privacy-and-Presence): what is published about players, only by their consent.
- [Rooms](Rooms): put devices into Home Assistant areas.

**Mirror your house**
- [Mirror Your House](Mirror-Your-House): set up Home Assistant for the Home Assistant twin.
- [Binding Blocks](Binding-Blocks): bind a block to a Home Assistant entity.
- [Control from Minecraft](Control-from-Minecraft): switch real devices from the game, with rates and loop protection.
- [MQTT Device Presets](MQTT-Device-Presets): mirror zigbee2mqtt, Tasmota, Shelly and ESPHome devices without Home Assistant.
- [Twin Troubleshooting](Twin-Troubleshooting): what a binding's health line means and what to do.

**Reference**
- [Commands](Commands): every `/mineqtt` command and permission.
- [Upgrading from v1](Upgrading-from-v1): what changes for worlds and configs from MineQTT v1.

**Project**
- [Roadmap](Roadmap): what each release brought and what is planned.
- [Changelog](https://github.com/OddHero/Mineqtt/blob/main/CHANGELOG.md): the changes of every release.

## Showcase

**Send redstone state to MQTT**

[![Send redstone state to MQTT](https://img.youtube.com/vi/o80VsFaYbnM/hqdefault.jpg)](https://www.youtube.com/watch?v=o80VsFaYbnM)

**Receive redstone state from MQTT**

[![Receive redstone state from MQTT](https://img.youtube.com/vi/bIY0cpPkwmU/hqdefault.jpg)](https://www.youtube.com/watch?v=bIY0cpPkwmU)

**Configuring topics using item stacks and named paper**

[![Configuring topics using item stacks and named paper](https://img.youtube.com/vi/w5Pt1TFN1m4/hqdefault.jpg)](https://www.youtube.com/watch?v=w5Pt1TFN1m4)

> **Note:** The third video shows v1's item slots. Devices no longer have slots: you set a device's topic on its *Advanced* tab or with a renamed paper. See [Raw Links](Raw-Links#setting-a-raw-link).
