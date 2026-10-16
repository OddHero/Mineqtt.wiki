Binding a block makes it follow a Home Assistant entity, or an [MQTT device](MQTT-Device-Presets). This page covers who may bind, the Home Assistant tab, the entity picker, and what each block mirrors. Set up Home Assistant first: [Mirror Your House](Mirror-Your-House#set-up-home-assistant).

## Who may bind

| Server | Who may bind and turn control on |
|---|---|
| Dedicated server | An operator, or a holder of `mineqtt:twin.bind` (binding) and `mineqtt:twin.control` (turning control on), who may also configure the block |
| Single player and LAN worlds | Everyone, every guest of a world opened to LAN included (see [Twin permissions](Commands#twin-permissions)) |

On top of that:

- The entity must match `twin.allowedEntities`, which no one bypasses.
- While the catalog runs, the entity must be labelled in Home Assistant.
- A binding is also judged for the block's owner. An ownerless block cannot be bound until someone claims it.
- The binding is judged again whenever the block loads and the config is reloaded. A binding the rules no longer allow is *Refused*, and works again once they do.

## Home Assistant tab

Every block that can follow or switch Home Assistant has a *Home Assistant* tab after *Controls*. Every change on the tab has a command twin (`/mineqtt devices setting <device> twin.…`) and needs the same rights.

### Mirroring blocks

On a Smart Lamp, Redstone Output, Smart Plug or Display Panel, the tab shows:

- **Its source:** *This block*, *Home Assistant* or *MQTT device*.
  - For Home Assistant: the bound entity, its name, id and area.
  - For an [MQTT device](MQTT-Device-Presets): the device, its preset and state topic.
- **Its settings**, as the type has them: control, invert, path, decimals, range, and what happens while the source is unavailable.

The source button:

- On an unbound block it steps *This block* → *Home Assistant* (which opens the [entity picker](#entity-picker)) → *MQTT device* → *This block*.
- On a bound block one press unbinds it.

### Triggers

- A Redstone Input shows its target.
- A Wall Switch shows its Left and Right targets.
- Each target has a × that removes it.

What triggers do is on [Control from Minecraft](Control-from-Minecraft#triggers).

### Health line

The tab's last line tells how the binding is doing. [Twin Troubleshooting](Twin-Troubleshooting#health-line) explains each state.

- While its control is paused, the line offers *Resume*.
- It counts the requests the [rates](Control-from-Minecraft#rates) refused since the block loaded or was resumed, e.g. "2 refused by the rate".
- Hovering the count names the last refused request's entity, for players who may configure the block.

## Entity picker

Click the entity (or *Pick…*) on the Home Assistant tab to open the picker.

- **Search:** type part of a name, id or area. The list narrows as you type. It shows at most 40 entities, grouped by Home Assistant area.
- **Domain:** one button steps through the domains the block can take.
- **Rows** show a colour swatch, the value, and *control* and *stale* badges.
- **Not seen yet:** an entity id typed in full that Home Assistant has not shared yet shows as "Use … (not seen yet)".
- **Bind:** Enter binds the selected row.
- **Rename:** while the block has its default name, *Rename* is on. It names the block after the entity once the bind went through.
- **Warnings:**
  - Before the first bind of a block Home Assistant knows, the picker warns that Home Assistant loses the block's own entities (see [What Home Assistant sees](#what-home-assistant-sees)).
  - On a block bound to an MQTT device it warns "Binding replaces its MQTT device <name> (<preset>)." instead.
- The list always shows the answer to the query and domain asked last.
- **Targets:** for a target, the picker lists only entities Minecraft may control: their domain is allowed by `twin.haActionAllowlist` and, while the catalog runs, they are labelled *MineQTT control*.

## Bind mode

The [Configurator](Configurator#modes)'s *Bind* mode opens the picker from the world:

1. Step the Configurator to *Bind*: sneak + right-click into the air. *Bind* comes after *Copy-Paste* in the cycle.
2. Click a block, also from up to 16 blocks away.
3. The block's Home Assistant tab opens with the picker. On a Wall Switch it asks Left or Right first.

## Binding by command

| Command | Does |
|---|---|
| `/mineqtt devices bind <device> <entity>` | Bind a device to an entity |
| `/mineqtt devices bind <device> none` | Unbind it |
| `/mineqtt devices bind <input> target target <entity>` | Set a Redstone Input's target |
| `/mineqtt devices bind <switch> target left\|right <entity>` | Set a Wall Switch button's target |
| `/mineqtt devices bind <device> preset <preset> <name>` | Bind an [MQTT device](MQTT-Device-Presets) through a preset |
| `/mineqtt devices setting <device> twin.<key> <value>` | Any row of the Home Assistant tab |

The `twin.` keys per type are listed in [Device settings](Commands#device-settings).

**Copy-Paste** mode copies a binding too:

- Each key is checked for the player who pastes it, as if they set it on the tab.
- A placed copy of a bound block is *Refused* unless its placer may bind it.
- It loses control unless its placer may turn control on.

## What each block mirrors

### Smart Lamp

- A light's state, brightness and colour, in one step: never a flash of the old colour. A light that is on at brightness 0 shows at 1.
- Or the on/off of a `switch`, `input_boolean`, `fan` or `binary_sensor`, in white at full brightness.
- Its effect stays a setting of the lamp.

### Redstone Output

- **On/off entities** give 15 and 0: switch, input_boolean, binary_sensor, light, fan, cover and lock (unlocked is on).
  - `twin.invert true` swaps them.
  - States in between (opening, unlocking) hold.
- **Numbers** map onto 0..15 over `twin.min`/`twin.max`, else over the entity's own range, else over 0..15. An `input_number` at 42.5 of 0..100 gives 6.
- **Attributes:** `twin.path attributes.brightness` reads an attribute: a light's brightness over 0..255, a fan's percentage over 0..100. An off light reads 0.
- **Option lists** (`input_select`, `select`) give the option's index.
- **A climate** gives its current temperature.
- Whether it acts as a switch or a gauge follows from the entity and the path, not from its `mode`.

### Smart Plug

- A `switch`, `input_boolean`, `light` or `fan`.

### Display Panel

Any readable entity, read-only.

- It shows the value with its unit (`20.0 °C`, `42.5%`) under the panel's name.
- It shows "Waiting for HA…" until a value arrives, and a grey "Unavailable".
- `twin.path` picks an attribute, as a value path: `state`, `attributes.brightness`, `attributes.forecast[0].temperature`, `attributes["unit.of"]`.
- `twin.decimals` (`auto`, 0-3) rounds numbers.
- `twin.min`/`twin.max` set the comparator's range.
- While it is bound, edits by players, commands and Home Assistant are refused. Change the entity in Home Assistant.

## While a block is bound

- **Loaded chunks only.** A mirroring block reads only while its chunk is loaded. It catches up from the retained statestream topics when it loads.
- **Unavailable or unknown entity.** The block holds its last value, tinted grey, with a puff of smoke now and then. `twin.unavailable off` turns it off instead. So a door piston does not move because a Zigbee stick rebooted.
- **Server restart.** A mirrored block keeps its state over a server restart. Its power-on behaviour applies only while it is unbound.
- **Paused features.** While it is bound:
  - its [Raw Link](Raw-Links) input is paused;
  - it joins no [group](Wires-and-Groups#groups);
  - Home Assistant `/set` commands to it are refused.

## What Home Assistant sees

> **Warning:** Binding a block replaces its own Home Assistant entities. Automations and dashboards that used them stop working.

- A bound block's own Home Assistant entities are replaced by one disabled diagnostic entity, *Binding*. It names the entity the block follows and how it is doing.
- This also happens when Home Assistant is offline during the bind, at its next start. `devices info` says so meanwhile.
- Unbinding brings the entities back with the same unique_ids:
  - Home Assistant 2026.x restores their names, areas and labels.
  - Older versions (2025.x) create new registry entries and keep the disabled *Binding* entity. Delete it by hand: Settings → Entities, show disabled.
- The Home Assistant tab warns before a first bind.
