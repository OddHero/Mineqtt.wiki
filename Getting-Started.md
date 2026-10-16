This page takes you from installing MineQTT to switching your first device over MQTT. Each step links to the page with the details.

## What you need

- Minecraft with **Fabric** or **NeoForge**, in one of the [supported versions](Home#supported-versions).
- The dependencies: **Fabric** needs Fabric API and Architectury API. **NeoForge** needs Architectury API.
- An MQTT broker that you run yourself, for example Mosquitto. A public broker is not safe ([why](Home#before-you-start-security)).
- Optional: Home Assistant 2025.2 or newer, with its MQTT integration connected to the same broker.

## 1. Install MineQTT

1. Download the jar for your loader and Minecraft version from [Modrinth](https://modrinth.com/mod/mineqtt) or the [GitHub releases](https://github.com/OddHero/Mineqtt/releases). It is named `MineQTT-<loader>-<mod version>+<minecraft>.jar`.
2. Put it in the `mods` folder, together with its dependencies.
3. Start the game or server. MQTT stays disabled until you set a broker in step 3.

## 2. Set up a broker

Give MineQTT its own broker user with a password, limited to MineQTT's topics. [Broker Setup](Broker-Setup#mosquitto-acl) has a ready Mosquitto config and ACL.

## 3. Connect MineQTT

Set these keys in the MineQTT config:

| Key | Example | Notes |
|---|---|---|
| `broker` | `tcp://192.168.1.10:1883` | Empty disables MQTT. Other forms (TLS, WebSocket): [Broker URI forms](Configuration#broker-uri-forms). |
| `username`, `password` | `mineqtt`, your password | The password can also come from `MINEQTT_PASSWORD` ([details](Configuration#password-from-the-environment)). |
| `protocol` | `5` | Set `3.1.1` for a broker without MQTT 5, such as Mosquitto 1.x. |

Where you set them, and when they apply:

- **Fabric:** open Mod Menu and the MineQTT config screen. Saving it writes `config/mineqtt.json` and, on an integrated server (single player or LAN), reconnects when you changed a connection setting. If you edit `config/mineqtt.json` by hand, do it while the game or server is stopped: the file is read at start.
- **NeoForge:** edit `config/mineqtt.toml`. MineQTT reloads it while the game runs and reconnects when a connection setting changed.
- `/mineqtt reconnect` rebuilds the connection from the config that is currently loaded.

Every other key is on the [Configuration](Configuration) page.

## 4. Check the connection

Run `/mineqtt status` (needs op level 2). It shows the connection, the broker, the protocol and the device counts.

- If your broker speaks only MQTT 3.1.1, the connection fails and the status says "if it only supports MQTT 3.1.1 set protocol: 3.1.1". Set `protocol` to `3.1.1`.
- Without commands, place a [Bridge Console](Bridge-Console) and right-click it: its *Bridge* tab shows whether MQTT is connected.

## 5. Place a device

1. Place a **Smart Lamp** (recipes: [Crafting](Crafting)).
2. Rename it with a name tag, for example `Kitchen Lamp`. The name tag is not used up. The action bar shows the new name and the state topic, such as `mineqtt/world_7f3a/kitchen_lamp`.
   - `world_7f3a` is the world's `bridgeId`. MineQTT generates one per world (`<world>_<4 hex>`). Set `bridgeId` in the config to choose it yourself.
3. Switch the lamp from any MQTT client, with a broker user that may write `mineqtt/#`:

   ```sh
   mosquitto_pub -h <broker> -u <user> -P <password> -t 'mineqtt/world_7f3a/kitchen_lamp/set' -m '{"state":"ON","brightness":128}'
   ```

   Do not publish the command retained (`-r`): MineQTT ignores retained commands.
4. Watch its state, which MineQTT publishes retained:

   ```sh
   mosquitto_sub -h <broker> -u <user> -P <password> -t 'mineqtt/world_7f3a/#' -v
   ```

All topics and payloads are on the [Devices](Devices) page.

## 6. Connect Home Assistant

1. Connect Home Assistant 2025.2 or newer to the same broker with its MQTT integration.
2. Which devices Home Assistant sees depends on `ha.expose`:
   - **Single player and LAN worlds:** every device is discovered.
   - **Dedicated servers:** only exposed devices. Expose one with `/mineqtt devices expose <device> on`.
3. Each device appears under a **MineQTT Bridge** device named after the world. The lamp `Kitchen Lamp` becomes `light.kitchen_lamp`.

Details: [Home Assistant](Home-Assistant).

## Next steps

- Connect redstone across servers: [Raw Links](Raw-Links#wireless-redstone).
- Link devices on the server, without the broker: [Wires and Groups](Wires-and-Groups).
- Configure devices from afar: [Configurator](Configurator).
- Put devices into Home Assistant areas: [Rooms](Rooms).
- Bring real Home Assistant entities into the game: [Mirror Your House](Mirror-Your-House).
- Every command: [Commands](Commands).
