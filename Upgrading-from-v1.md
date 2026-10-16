This page lists what changes when a world or server made with MineQTT v1 runs the current version. Blocks keep their ids, items and settings. Where you have to do something yourself, the section says so.

What you may have to do yourself:

- A customised v1 `baseTopic` is kept: extend the broker ACL for it ([Config](#config)).
- With a broker ACL, give MineQTT write access to the v1 status topic for the first start ([Retained messages](#retained-messages)).
- A Block Sensor or Block Emitter topic that breaks the topic rules stops working; `/mineqtt devices info` shows why ([Block Observer and Block Placer](#block-observer-and-block-placer)).
- A Light Remote whose lamps were not found loses its topic: wire it yourself ([Wall Switch](#wall-switch)).
- A world an earlier v2 test build already migrated: check each lamp's area and device automations in Home Assistant ([Home Assistant](#home-assistant)).

## Renamed blocks

The blocks are named after what they are now. Their ids are unchanged, so existing blocks and items stay what they are.

| v1 name | Current name |
|---|---|
| RGB LED Subscriber | Smart Lamp |
| Redstone Emitter | Redstone Output |
| Redstone Publisher | Redstone Input |
| Motion Sensor | Presence Sensor |
| Temperature Sensor | Climate Sensor |
| Light Remote | Wall Switch |
| Terminal | Bridge Console |
| Block Sensor | Block Observer |
| Block Emitter | Block Placer |
| Game Time Timer | Daylight Timer |
| Cyberdeck | Configurator |

Some v1 blocks turn into another block or are retired:

| v1 block | Becomes |
|---|---|
| Humidity Sensor | a Climate Sensor ([Climate Sensor](#climate-sensor)) |
| Static Publisher | a Redstone Input ([Static Publisher](#static-publisher)) |
| Dynamic Publisher, Topic Relay | retired, they do nothing ([Retired blocks](#retired-blocks)) |

Blocks keep their ids, items and settings. Since 0.8.0 every block that talks MQTT is a [device](Devices); the retired Dynamic Publisher and Topic Relay talk no MQTT any more ([Retired blocks](#retired-blocks)).

## Config

- `brokerUrl` becomes `broker`. The old public default `test.mosquitto.org` is not carried over.
- `clientId` is no longer used.
- A default `baseTopic` becomes `mineqtt`. A customised one is kept: extend the [broker ACL](Broker-Setup#mosquitto-acl) for it.
- The old file is kept as a `.v1.bak`.

All current keys are on the [Configuration](Configuration) page.

## Topics

- Devices now publish under `mineqtt/<bridgeId>/…` ([Devices](Devices#topics)).
- The topics in the item slots keep working as [Raw Links](Raw-Links). This includes wireless redstone links between blocks and between servers.
- v1 lamps also keep publishing `<topic>/state`.

## Device slots

- Seven devices have no item slots any more: the lamp, the Redstone Output and Input, the Presence Sensor, the Smart Plug, the Climate Sensor and the Wall Switch.
- What their slots held is kept with the block. The [Diagnostics tab](Using-Devices#diagnostics-tab)'s *Eject* hands it out, and breaking the block drops it. Nothing is lost.
- Spawn eggs in a Motion Sensor's filter slots became its mob filter.
- Comparators and hoppers no longer see these seven blocks as containers.

## Smart Plug

- A plug keeps its topic as its Raw Link, its custom payloads, its owner and whether it was on.
- It now remembers that it was on across restarts. v1 forgot it, so a `TOGGLE` after a restart did nothing.
- It no longer echoes its own `ON`/`OFF` back to its topic. v1 did, and heard itself.
- It ignores levels such as `7` on its Raw Link, as v1 did.
- It is switched on its device topic `…/<slug>/set`, or by Home Assistant as an outlet ([Smart Plug](Devices#smart-plug)).

## Climate Sensor

- A Temperature Sensor becomes a Climate Sensor in place.
- A Humidity Sensor turns into one the first time its chunk loads. It faces the same way and keeps its topic, owner, interval and anvil name. It keeps publishing the humidity on its topic.
- Readings are now worked out the same way for every sensor at the same spot. They no longer jump by up to a degree at random.
- A jungle is no longer colder than a desert.
- The payload has a decimal point on every server. v1 wrote `21,5` on a German one.
- A Humidity Sensor item turns into a Climate Sensor when a player carries it. One in a chest becomes one when you put it alone in the crafting grid or in a crafter ([Conversions](Crafting#conversions)).

## Static Publisher

- It turns into a Redstone Input the first time its chunk loads, with its topic, owner and anvil name.
- Its message becomes the Raw Link's on payload (`true` if it had none).
- The message is sent only when the signal rises, never when it falls, and not retained, exactly as v1 published it. The Advanced tab shows *Rising edges to*, and its retain stays off.
- You now set the message in the Advanced tab's *On* field ([Setting a Raw Link](Raw-Links#setting-a-raw-link)).
- The Redstone Input reports its signal to Home Assistant, as every input does.
- It no longer passes the signal on to the blocks around it, as the Static Publisher did while powered.
- A Static Publisher item turns into a Redstone Input when a player carries it. One in a chest becomes one when you put it alone in the crafting grid or in a crafter.

## Wall Switch

The Light Remote is now the [Wall Switch](Devices#wall-switch) (same block and item): a plate with two buttons on a wall.

- A Light Remote placed in v1 faces north, also where it stands free.
- Its screen of light commands is gone, and so is the explorer's Remote tab. Publish light JSON from the [explorer](Configurator#explorer)'s *Publish* tab instead.
- Its topic slots' items are kept as legacy items (Diagnostics tab, *Eject*).

When it first loads, its v1 topic is matched against the lamps on this server:

1. A Smart Lamp of the same owner that listens on that topic, or the legacy group of lamps that shared it, gets a [wire](Wires-and-Groups#wires) from the switch's `press`. A press then toggles the lamp, also without the broker.
2. Lamps far away are found too. The switch waits for lamps that have not loaded since the upgrade, however long that takes.
3. Lamps that MineQTT knows nothing of yet get one minute while the switch is loaded.
4. Otherwise its topic is dropped, with a line in the server log. Wire it yourself in [Link mode](Configurator#link-mode).

## Timers

The Interval Timer, the Game Time Timer (now the Daylight Timer), the Alarm Clock and the Cron Timer become [devices](Timers) in place.

- They keep their settings, counters, owner and anvil name.
- The items of their old slots are kept as legacy items (Diagnostics tab, *Eject*).
- A v1 Alarm Clock without an alarm becomes a disabled one set to 06:00.
- An interval over 1 000 000 is clamped.
- Their slots never published, so they get no Raw Link.
- Their items count against [`limits.maxDevicesPerPlayer`](Configuration#limits).

Fixes compared with v1:

- A Daylight Timer or Alarm Clock at or near sunrise fires once a day. v1 fired twice around the day boundary.
- A Cron Timer's `*/n` and `v/n` steps take every n-th value. v1 took every value, so `0 */5 * * * * *` fired every second ([Cron Timer](Timers#cron-timer)).
- A *Trigger now* during a pulse is refused with the reason.

## Block Observer and Block Placer

**Block Sensor.** It is now the [Block Observer](Block-Observer-and-Placer#block-observer), a device.

- Its topic becomes its Raw Link on the same topic (not retained).
- Its data mode becomes its `payload`.
- Its slot items are kept as legacy items.
- The `full` payload carries block entity data only with [`blockObserver.exportBlockEntityData`](Configuration#block-placer-and-block-observer) ([Block Observer payloads](Block-Observer-and-Placer#block-observer-payloads)).

**Block Emitter.** It is now the [Block Placer](Block-Observer-and-Placer#block-placer), a device. It listens on its v1 topic as its Raw Link.

- It places only blocks of `#mineqtt:placeable` ([What a Block Placer places](Block-Observer-and-Placer#what-a-block-placer-places)).
- It never acts on NBT, block entity data, a property-only edit, a display name or a retained message.
- By default the block's item comes from the container behind it ([Items and containers](Block-Observer-and-Placer#items-and-containers)).
- Its test tab is gone.
- A block it placed in v1 is never cleared.

**Their topics.** Block Sensor and Block Emitter topics follow the Raw Link rules of every device ([Allowed topics](Raw-Links#allowed-topics)).

- The topic stays its owner's (grandfathered), under the hard denies.
- These topics no longer work after the upgrade: a wildcard filter (`+`, `#`), a topic longer than 256 bytes, a topic under the discovery prefix (e.g. `homeassistant/status`) and a topic under any bridge's `bridge/` level. `/mineqtt devices info` shows why.
- A sensor and an emitter on one topic keep talking to each other on the server alone, also without the broker.

## Bridge Console

The Terminal is now the [Bridge Console](Bridge-Console) (same block and item). It shows the bridge's state and the devices you may configure.

- A Terminal placed in v1 faces north.
- A new one faces the player who places it.

## Retired blocks

The Dynamic Publisher and the Topic Relay are retired and do nothing any more.

- They neither subscribe nor publish, ignore redstone and have no screen.
- Neither passes a redstone signal on any more.
- A placed one keeps its look and the items its slots held. Break it, with any tool or by hand, to get a Network Chip and those items back.
- Right-clicking it says so, and so does the item's tooltip.
- Their items no longer show in the creative tab, and no recipe makes or uses them.

Replacements:

- **Dynamic Publisher:** the MineQTT Bridge device now reports the players online, the time of day and the weather ([Bridge telemetry](World-Telemetry#bridge-telemetry)). Its tick count and dimension readings have no replacement.
- **Topic Relay:** copy topics to other topics in Home Assistant, Node-RED or a broker bridge instead. A block that republishes any topic it can read to any topic it may write would bypass the topic allowlist.

## Wireless redstone

Redstone Input Raw Links are now published retained, also for blocks placed in v1 ([Wireless redstone](Raw-Links#wireless-redstone)). The exceptions:

- an input with a custom `TOGGLE` payload;
- an input that was a Static Publisher.

## Recipes and hoppers

- **Recipes:** every block now has a 26.2 recipe behind the Network Chip ([Crafting](Crafting)). The v1 Block Sensor, Block Emitter and Terminal recipes are replaced, and the retired blocks are no longer craftable.
- **Hoppers:** hoppers, droppers and item pipes no longer move items into or out of a MineQTT block's slots (v1 let them). Only the block's screen does.

## Owners

v1 saved a block's owner by name only. The name is now resolved to the player's UUID.

- **Online-mode servers** ask Mojang's profiles once the block loads.
  - Until the name is resolved, the owner gets only what everyone gets, and the block's screen says "not verified yet".
- **Offline-mode servers** bind the player of exactly that name (case included) when that player is online as the block loads, clicks it or, for a device, joins.
  - Until then, the player of exactly the owner's name counts as the owner.
  - Behind a proxy that forwards online UUIDs, that player counts as the owner only from the moment they are bound.
- From then on only that player is the owner, also after a rename.
- A player who merely has the owner's name is not the owner. Examples: an account that took a renamed player's old name, or one whose name differs only in case.
- A world moved from offline to online mode keeps the owners it bound. No online player carries their offline UUIDs.

## Retained messages

- State, availability and discovery are now retained. Commands still are not.
- v1's retained `Offline` on its status topic (`<v1 baseTopic>/<statusTopic>`, for example `minecraft/status` or `minecraft-<clientId>/status`) is cleared once.
- With a broker ACL, MineQTT needs write access to that topic for the first start after the upgrade ([Mosquitto ACL](Broker-Setup#mosquitto-acl)).

## Home Assistant

- v1 lamps keep their entities: the same `light.…` entity id and history.
- They keep their devices too. The "MineQTT RGB LED" device of each topic becomes the MineQTT device, with its device id, area and device automations.
- Lamps that shared one topic become one [group](Wires-and-Groups#groups) and stay one light.
- This also works for lamps in chunks nobody visits, and when Home Assistant is offline during the upgrade.

### Worlds an earlier v2 test build migrated

This applies only if an earlier v2 test build already migrated your world. That build left an empty "MineQTT RGB LED" device next to each migrated lamp.

- The device config now names both devices. Each lamp keeps its `light.…` entity id and history.
- **Home Assistant 2026.10** logs "Invalid device info … already registered" for those lamps. It does not add their sensors until its next restart. Then it keeps one of the two devices (which one varies) and removes the other.
- **Older versions such as 2025.2** keep both devices without errors. Delete the empty device under Settings → Devices. If that fails with "Unknown error", restart Home Assistant and delete it again.

> **Warning:** Either way, a lamp can end up on the device the test build made. That device has a different device id and not the old device's area, so device automations aimed at the old device stop working. Check each lamp's area and device automations afterwards and set them again.

## Lamp state

- The shared state per topic (`mineqtt_topic_states.json`) is imported once.
- Afterwards each lamp has its own state, and lamps that shared a topic form a group.
- The old file is left untouched.
