The last line of a block's [Home Assistant tab](Binding-Blocks#home-assistant-tab), and the `Twin:` line of `/mineqtt devices info <device>`, tell how a binding is doing. Find the line in the table, then follow the checks in its section.

## Health line

| Health line | Meaning | What to do |
|---|---|---|
| Waiting for Home Assistant | Nothing arrived for the entity yet | [Check statestream](#waiting-for-home-assistant) |
| Live | Values arrive as Home Assistant changes them | Nothing |
| Retained (may be old) | Only stored values since Home Assistant's last start | Normal right after a restart; [details](#retained-may-be-old) |
| Unavailable in Home Assistant / Unknown in Home Assistant | Home Assistant says so | Fix the device in Home Assistant. The block holds (or turns off with `twin.unavailable off`) |
| Not shared by Home Assistant | The catalog runs and does not list the entity | Label it *MineQTT read* (or *MineQTT control*); [details](#not-shared-by-home-assistant) |
| Refused | The server's rules refuse the binding now (hover for the reason) | [Check the rules](#refused) |
| Control paused | More than 8 requests in 10 s | Remove the loop, then *Resume* ([Control paused](Control-from-Minecraft#control-paused)) |
| a request waits, then "no change from Home Assistant" | Home Assistant did not report a change within 5 s | [Check the control blueprint](#no-change-from-home-assistant) |
| answered not_labelled (or another answer) | The control blueprint refused | [Fix by answer](#answered-not_labelled-or-another-answer) |
| Twin off: … | The server reads no Home Assistant entities | Set what it names (`twin.allowedEntities`, `twin.statestreamBase`) |
| Waiting for the MQTT device | Nothing arrived on the preset's state topic yet | [Check the device](#waiting-for-the-mqtt-device) |
| The MQTT device reports unavailable | The device's state reads `unavailable` | [Fix the device](#the-mqtt-device-reports-unavailable) |
| Unknown on the device's topic | A message arrived but the preset finds no state in it | [Choose the matching preset](#unknown-on-the-devices-topic) |
| … · N refused by the rate | N requests of this device were refused by the rates since it loaded or was resumed | [Click less often or slow the redstone](#n-refused-by-the-rate) |

### Waiting for Home Assistant

Nothing arrived for the entity yet. Check:

- Is the entity in the statestream `include:`, and has Home Assistant restarted since? ([Step 1 of the setup](Mirror-Your-House#1-publish-the-entities-states-with-mqtt_statestream))
- Does `twin.statestreamBase` equal statestream's `base_topic`?
- `/mineqtt twin show <entity>` shows what MineQTT knows.

### Retained (may be old)

Only stored values arrived since Home Assistant's last start.

- This is normal right after a restart. It turns *Live* with the next change or catalog.
- If it stays, install the catalog blueprint.
- Meanwhile a right-click sends a toggle.

### Not shared by Home Assistant

The catalog runs and does not list the entity.

- Label it *MineQTT read* (or *MineQTT control*).
- If `/mineqtt twin status` names its domain's list as refused (larger than 64 KiB), share fewer entities of that domain.

### Refused

The server's rules refuse the binding now. Hover for the reason.

- Usually it is `twin.allowedEntities`, the twin being off, or the owner's `mineqtt:twin.bind` (see [Who may bind](Binding-Blocks#who-may-bind)).
- It heals when the rules allow it.

### No change from Home Assistant

A request waits, then shows "no change from Home Assistant": Home Assistant did not report a change within 5 s. Check:

- Is the control blueprint's automation on, and does its request topic match? `/mineqtt twin ping` tests it.
- Is the entity in the statestream include?

### Answered not_labelled (or another answer)

The control blueprint refused the request. Fix it by its answer:

| Answer | Fix |
|---|---|
| `not_labelled` | Label the entity *MineQTT control* |
| `domain_not_allowed` | Add the domain to the blueprint's allowed domains (and to `twin.haActionAllowlist`) |
| `no_such_entity` | The entity is gone (renamed in Home Assistant?). Bind it again |

### Waiting for the MQTT device

Nothing arrived on the preset's state topic yet (an [MQTT device](MQTT-Device-Presets)). Check:

- Is the device's name spelled as the device publishes it, and is it the right preset?
- The tab's tooltip (and `devices info`) shows the state topic. Does the device publish there, retained?
- A device that publishes only on changes shows up with its next change.

### The MQTT device reports unavailable

The device's state reads `unavailable`.

- Fix the device. The block holds (or turns off with `twin.unavailable off`).
- Its last will is not read: a device that drops off keeps its last state.

### Unknown on the device's topic

A message arrived, but the preset finds no state in it: it is not JSON, too large, has nothing at the preset's state path, or reads `unknown`.

- Choose the preset that matches the device's firmware and payload: a zigbee2mqtt light or switch, Tasmota, Shelly Gen2, ESPHome, or a generic topic ([Built-in presets](MQTT-Device-Presets#built-in-presets)).

### N refused by the rate

The line ends in "… · N refused by the rate". N requests of this device were refused by the [rates](Control-from-Minecraft#rates) since it loaded or was resumed: 4 a second per device and per player, `twin.maxRequestsPerSecond` per server.

- Click less often or slow the redstone.
- Hover for the last one's entity (players who may configure the block).
- A state the world asked for is not refused, but waits.

## Twin status warnings

`/mineqtt twin status` also warns about two things:

- **An old catalog.** The catalog is older than 30 minutes. Is its automation on?
- **No live updates.** A mirrored entity's catalog value changes (another state or other attributes) twice while no live value arrives. The warning reads "no live updates: add it to the mqtt_statestream include".
  - It never names scenes, scripts and buttons, which change only when triggered.
  - Home Assistant restarts alone never cause it: a restart re-dates every restored entity without changing it.
