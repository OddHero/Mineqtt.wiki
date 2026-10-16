MineQTT talks to an MQTT broker that you configure. This page shows how to keep that broker private, with a Mosquitto example.

## Use a private broker

MineQTT connects to a separate MQTT broker, set with the `broker` key ([Configuration](Configuration#connection)).

> **Warning:** On a public broker, anyone can trigger your redstone, send unfiltered data to your server or world, and read the signals you send.

- Use a self-hosted broker with a password and an ACL, as in [Mosquitto ACL](#mosquitto-acl).
- MQTT stays disabled until you configure a broker.
- Give MineQTT its own broker user and limit it to its namespaces.

## Mosquitto ACL

```
# mosquitto.conf
allow_anonymous false
password_file /mosquitto/config/passwd
acl_file /mosquitto/config/acl

# acl
user mineqtt
topic readwrite mineqtt/#
topic readwrite homeassistant/#
topic read ha_statestream/#
# Raw-link topics outside mineqtt/ that your worlds still use from v1, for example:
# topic readwrite home/#
# Worlds upgraded from v1: a v1 baseTopic that the migration kept needs its own line instead of mineqtt/#:
# topic readwrite <v1 baseTopic>/#
# and the v1 status topic (<v1 baseTopic>/<statusTopic>) must be writable once, so its retained Offline can be cleared:
# topic write minecraft/status

user homeassistant
topic readwrite #
```

What the lines do:

| Line | Why |
|---|---|
| `topic readwrite mineqtt/#` | MineQTT's own topics (`baseTopic`). |
| `topic readwrite homeassistant/#` | Home Assistant discovery (`discoveryPrefix`). |
| `topic read ha_statestream/#` | The [Home Assistant twin](Mirror-Your-House) reads Home Assistant's states. Keep it read-only. |
| `# topic readwrite home/#` | Only if your worlds still use [Raw Link](Raw-Links) topics outside `mineqtt/` from v1. |
| `# topic readwrite <v1 baseTopic>/#` | Only for worlds upgraded from v1 whose v1 `baseTopic` the migration kept. It replaces the `mineqtt/#` line. |
| `# topic write minecraft/status` | Only for worlds upgraded from v1: the v1 status topic (`<v1 baseTopic>/<statusTopic>`) must be writable once, so its retained `Offline` can be cleared. |

## Retained messages

MineQTT publishes retained messages on `mineqtt/shared/#` and on the Raw Link topics of Redstone Inputs. Its user needs write access *with retain* there.

- Mosquitto's `readwrite` includes retain.
- Brokers with a separate retain permission (EMQX, HiveMQ, VerneMQ) must grant it to the MineQTT user of every server that shares those topics.

## Brokers and no-local

A Redstone Output whose chunk loads after a Redstone Input on the same server changed its Raw Link topic gets the new level from the broker's retained copy.

- That copy was published by the server's own client. MineQTT subscribes with MQTT 5 *no-local*, which a strict reading of the specification extends to retained messages.
- Mosquitto 2 delivers the copy anyway.
- A broker that withholds it leaves such an output at its saved level until the input's next change.
- Outputs on other servers and on MQTT 3.1.1 are not affected.

To test your broker, run:

```sh
./gradlew :common:26.2:verifyBrokerSmoke --args=host:port
```

"own retained message on a no-local subscribe: yes" means your broker delivers it.

## Write access to shared topics

Give other broker users write access to `mineqtt/shared/#` and to Raw Link topics only if you trust them.

> **Warning:** A retained message there sets a Redstone Output or a Smart Plug when the server starts. See [Retained values at server start](Raw-Links#retained-values-at-server-start).

## Protected topics

- Keep `topic read ha_statestream/#` read-only for MineQTT's user.
- Inside the game, nobody can publish into these topics, not operators and not the console, even when `acl.rawAllow` covers them:
  - the statestream namespace (`twin.statestreamBase`);
  - any MineQTT server's `bridge/` level: `<baseTopic>/+/bridge/#` and `mineqtt/+/bridge/#`, e.g. `mineqtt/shared/bridge/…`.
- The Block Placer (formerly the Block Emitter) listens through its Raw Link under the same rules as every device. It never acts on a retained message.
- To limit who may send broadcast text into the chat, see [Broadcast text](World-Telemetry#broadcast-text).

## Home Assistant twin topics

With the [Home Assistant twin](Mirror-Your-House) on a broker that other clients share, keep the twin's topics to the two parties that own them:

- Home Assistant runs a request on `mineqtt/+/bridge/ha_request` as if Minecraft had sent it.
- Minecraft trusts what arrives under `ha_statestream/#`.

| Topic | Only these users may publish it |
|---|---|
| `mineqtt/+/bridge/ha_request` | MineQTT's users |
| `mineqtt/+/bridge/ha_sync` | MineQTT's users |
| `mineqtt/+/bridge/ha_response` | Home Assistant's user |
| `ha_statestream/#` (statestream) | Home Assistant's user |
| `ha_statestream/_mineqtt/#` (the catalog blueprint's) | Home Assistant's user |

Mosquitto's grants only add up. So give no other user a line that covers those topics (`#`, `mineqtt/#`, `ha_statestream/#`).

## Several servers on one broker

Give each MineQTT server its own broker user, limited to its own bridge. Then one server cannot send requests in another's name.

1. Set `bridgeId` in each server's config, so the topic stays fixed.
2. Give each server a user for its own bridge, plus the Raw Link lines from [Mosquitto ACL](#mosquitto-acl) that it needs.

For a server with `"bridgeId": "survival"`:

```
user mineqtt_survival
topic readwrite mineqtt/survival/#
topic readwrite mineqtt/shared/#
topic readwrite homeassistant/#
topic read ha_statestream/#
```
