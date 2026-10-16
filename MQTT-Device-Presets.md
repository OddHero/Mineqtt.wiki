A Smart Lamp, Smart Plug, Redstone Output or Display Panel can mirror an MQTT device directly, without Home Assistant, through a *preset*. This page lists the built-in presets and explains how to bind, control and add your own.

## What a preset does

- A preset makes an MQTT device's topics look like a Home Assistant entity of one kind.
- A block bound to an MQTT device works on a server whose [Home Assistant twin](Mirror-Your-House) is off, and is not shown as "Twin off" there.
- Players who may configure the block see the device, the preset and its state topic. Everyone else reads "Bound to an MQTT device".

## Binding an MQTT device

### On the Home Assistant tab

1. Open the block's [Home Assistant tab](Binding-Blocks#home-assistant-tab) and step the source to *MQTT device*.
2. Pick a preset with the preset button. It cycles through the presets the block may follow (at most 40; more by command).
3. Type the device's name into *Device name* and press Enter, or leave the field. That binds it.

- Stepping the preset of a bound device switches its preset (`twin.preset`).
- Any change of the preset or the device's name turns control off, even to a preset of the same kind: the command topic changes and is checked again. Turn control on again on the tab.

### By command

| Command | Does |
|---|---|
| `/mineqtt devices bind <device> preset <preset> <name>` | Bind the block to a device through a preset |
| `/mineqtt devices setting <device> twin.device "<preset> <name>"` | The same, as a setting |
| `/mineqtt devices setting <device> twin.preset <preset>` | Switch the preset of the device already named |

### Switching to a Home Assistant entity

Pick an entity, with [Bind mode](Binding-Blocks#bind-mode) or the [entity picker](Binding-Blocks#entity-picker). The picker warns that the binding replaces the MQTT device.

## Built-in presets

All built-in presets are in the `mineqtt` namespace. `<name>` is the device's name as you bind it.

| Preset | Kind | State topic | Command topic |
|---|---|---|---|
| `mineqtt:zigbee2mqtt_light` | light | `zigbee2mqtt/<name>` | `zigbee2mqtt/<name>/set` |
| `mineqtt:zigbee2mqtt_switch` | switch | `zigbee2mqtt/<name>` | `zigbee2mqtt/<name>/set` |
| `mineqtt:zigbee2mqtt_sensor` | sensor | `zigbee2mqtt/<name>` | — |
| `mineqtt:zigbee2mqtt_contact` | binary sensor | `zigbee2mqtt/<name>` | — |
| `mineqtt:tasmota_power` | switch | `stat/<name>/POWER` | `cmnd/<name>/POWER` |
| `mineqtt:shelly_gen2_switch` | switch | `<name>/status/switch:0` | `<name>/command/switch:0` |
| `mineqtt:esphome_light` | light | `<name>/state` | `<name>/command` |
| `mineqtt:esphome_sensor` | sensor | `<name>/state` | — |
| `mineqtt:generic_topic` | sensor | the whole topic is the name | — |
| `mineqtt:generic_switch` | read-only on/off | the whole topic is the name | — |

## Permissions and topics

- **Binding** needs `mineqtt:twin.bind`, but not `twin.allowedEntities` or a statestream base. The broker ACL is the gate.
- **State topics** are readable without an `acl.rawAllow` entry, but never inside:
  - the statestream namespace;
  - the twin's own request traffic;
  - this server's own device and group topics.
- **Turning control on** (`twin.control`, `mineqtt:twin.control`) needs the command topic in [`acl.rawAllow`](Configuration#topic-access), e.g. `zigbee2mqtt/+/set` or `cmnd/+/POWER`. It must be allowed for the binder and for the device's owner.
- **Every command** is checked again for the owner when it is sent.

## Control

With control on, using the block publishes the preset's command:

- a toggle while the device's state is only retained;
- else the explicit state;
- typed values only.

The block follows when the device reports the change. The [rates](Control-from-Minecraft#rates), the [pause](Control-from-Minecraft#control-paused) and the rules of [Loops](Control-from-Minecraft#loops-and-what-may-send-requests) apply as for Home Assistant.

## Custom presets

Datapacks add presets as `data/<namespace>/mineqtt/binding_presets/<id>.json`. A preset file holds:

- the kind;
- the state and command topics, with `{device}` for the device's name;
- the state's path and on/off spellings;
- attributes;
- command templates with typed placeholders such as `{brightness}`, `{red}`, `{color_temp_mired}`;
- ranges that clamp them.

The built-in Tasmota preset ([`tasmota_power.json`](https://github.com/OddHero/Mineqtt/blob/main/common/src/main/resources/data/mineqtt/mineqtt/binding_presets/tasmota_power.json)) is a short example:

```json
{
  "name": "Tasmota POWER",
  "kind": "switch",
  "state_topic": "stat/{device}/POWER",
  "on": "ON",
  "off": "OFF",
  "command_topic": "cmnd/{device}/POWER",
  "commands": {
    "turn_on": "ON",
    "turn_off": "OFF",
    "toggle": "TOGGLE"
  }
}
```

The other built-in presets are in the same [folder](https://github.com/OddHero/Mineqtt/tree/main/common/src/main/resources/data/mineqtt/mineqtt/binding_presets).

- A bad file is skipped, with a warning naming its problems.
- `/reload` loads the presets again and judges every binding anew.
- `/mineqtt twin status` counts the loaded presets and devices.

## Limitations

- Availability (last will) topics are not read yet. An offline device keeps its last state.
- Presets cannot be triggers of a Redstone Input or Wall Switch.
