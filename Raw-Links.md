A Raw Link is one extra MQTT topic on a device, next to its [device topics](Devices#topics). It carries plain payloads such as `ON` or `7`, as the item slots of MineQTT v1 did. Raw Links are how you build wireless redstone, inside one world or between servers that share a broker.

## What a Raw Link is

- The topic a device had in its v1 item slots (named paper) still works as its Raw Link.
- Outputs, plugs and lamps follow it.
- Inputs and sensors publish to it with the v1 payloads: `ON`/`OFF`, `TRUE`/`FALSE`, `0`-`15`, `TOGGLE`, or your custom on/off payloads.
- The Wall Switch publishes its event names to it.
- Wireless redstone on one server keeps working while the broker is down.

What each device does with its Raw Link:

| Device | Raw Link |
|---|---|
| [Smart Lamp](Devices#smart-lamp) | Follows it; also takes plain colour names and `#rrggbb` |
| [Redstone Output](Devices#redstone-output) | Follows it |
| [Smart Plug](Devices#smart-plug) | Follows v1's plug payloads (`ON`/`OFF`, `TRUE`/`FALSE`, `1`/`0`, `TOGGLE`, custom payloads; no levels) |
| [Redstone Input](Devices#redstone-input) | Publishes every edge, retained; see [Wireless redstone](#wireless-redstone) |
| [Presence Sensor](Devices#presence-sensor) | Publishes its count |
| [Climate Sensor](Devices#climate-sensor) | Publishes the reading `raw_value` names, at every reading |
| [Wall Switch](Devices#wall-switch) | Publishes event names such as `press_left`, never retained |
| [Display Panel](Devices#display-panel) | Follows the topic's retained value; blank text clears it |
| [Timers](Timers#raw-link) | Publish `ON` on each fire, never retained |
| [Block Observer](Block-Observer-and-Placer#block-observer-payloads) | Sends its `payload` on every change, never retained |
| [Block Placer](Block-Observer-and-Placer#block-placer) | Takes `place`, `clear` or a block |
| [Entity Observer](Container-and-Entity-Observer#entity-observer-payloads) | Sends its `payload` whenever it changes |
| [Vibration Sensor](Security-Devices#vibration-sensor) | Publishes each vibration's frequency, never retained |

The Container Observer, the Speaker, the Smart Lock, the Alarm Panel and the Signal Beacon have no Raw Link.

## Setting a Raw Link

Devices have no item slots any more. You set the Raw Link in one of three ways. The *Advanced* tab and renamed paper need the right to configure the device; the command needs op level 2 ([Permissions](Commands#permissions)).

### On the Advanced tab

The device screen's *Advanced* tab edits the Raw Link. Pick a mode:

| Mode | You type | Topic used |
|---|---|---|
| *Channel* | An item or paper name | The server picks the topic, as it did for the v1 slots; see [Item and paper names](#item-and-paper-names) |
| *Private* | An item or paper name | The owner's own subtree `<base>/<bridgeId>/raw/players/<owner>/…`, which only the owner's devices use (v1's private mode; the device needs an owner) |
| *Topic* | A full topic | Exactly as typed, if the server's allowlist lets both you and the device's owner use it |

- Enter or Save sends it.
- The tab shows the topic the link listens on or sends to, or why it is refused.
- Inputs and sensors also have a retain switch (their default is marked) and QoS 0 or 1.
- A Wall Switch, whose link carries events, has the QoS only.
- Outputs, lamps and inputs also have the custom on and off payloads.

### With renamed paper

Use a renamed paper on a device that has a Raw Link. It sets the link's channel to the paper's name without opening the screen.

- The paper is not used up.
- The action bar says where the link went.

### By command

`/mineqtt devices raw <device> …` sets the channel, private channel or topic, clears the link, and sets retain, QoS and the on and off payloads. Every form is in [Raw Link commands](Commands#raw-link-commands).

## Allowed topics

- In a level that another mod copies while the server runs, a Raw Link gets a topic of its own per level; see [Copies and Instances](Copies-and-Instances#raw-links-stay-in-their-level).
- Players may only use topics in `acl.rawAllow` ([Topic access](Configuration#topic-access)).
- By default that is `mineqtt/shared/…` and their own `<base>/<bridgeId>/raw/…`.
- Topics that v1 blocks already used keep working for their owner.
- Some topics are closed to everyone, operators included; see [Protected topics](Broker-Setup#protected-topics).

## Item and paper names

A channel is an item or paper name, as in the v1 slots.

- A channel that the allowlist does not cover as written becomes `mineqtt/shared/<name>`:
  - stone is `mineqtt/shared/minecraft/stone`
  - paper named `garage` is `mineqtt/shared/garage`
- Operators get no exception here. Blocks with the same item or paper therefore talk to each other on one server, and across servers that share the broker and allow the same topics.
- Paper named with a full topic, such as `mineqtt/shared/garage`, is used as written.
- **The exception:** a topic its owner's v1 blocks already used stays as written, for that owner only. A v1 Redstone Output on `minecraft/stone` follows its owner's new stone links, but not another player's, which go to `mineqtt/shared/minecraft/stone`.
- When a link moves or is refused, the player who set it (or its owner) is told in chat and in the action bar. The device screen shows why.

## Wireless redstone

A Redstone Input publishes every edge on its Raw Link *retained*. The topic therefore always holds the current level. An output on another server, or one that loads later or restarts, picks the level up when it subscribes.

**When an input publishes**

- On every edge.
- Its live level again after every reconnect (a broker restarted without persistence holds nothing).
- Once after its chunk loads.
- While the broker is unreachable, only the last level waits.
- Unloading a chunk publishes nothing.

**Breaking or moving an input**

- Breaking the input, or moving its link to another topic, publishes its off payload (`false` or the custom off payload) retained to the old topic, so nothing stays on.
- Other inputs of the same server on that topic then publish their own level again.
- With several inputs on one topic, the last one to publish wins.

**Exceptions**

- An empty payload never switches anything. It only deletes a retained message.
- An input with a custom `TOGGLE` payload is not retained: a stored toggle would flip every receiver again whenever it subscribes. It publishes its edges only, as in v1.
- An input converted from a Static Publisher publishes rising edges only, with its on payload: an event, never retained and never published again on its own ([Upgrading from v1](Upgrading-from-v1#static-publisher)).
- Presence Sensor counts and Climate Sensor readings are not retained.
- Worlds from v1 switch to retained automatically.

**Forgotten inputs**

An input forgotten without breaking its block in the game leaves its last level on the Raw Link topic. That happens with `/mineqtt devices remove`, or with `prune` after the block vanished while its chunk was unloaded. Publish an empty retained message on the topic to delete it.

## Retained values at server start

- As in v1, a Redstone Output and a Smart Plug apply the retained value on their Raw Link when they subscribe.
- A Block Placer never does.
- Device `/set` topics, in contrast, ignore retained messages ([Commands](Devices#commands)).

> **Warning:** Whoever may publish retained messages to Raw Link topics can change the world when the server starts. Limit write access to them in the broker ACL; see [Write access to shared topics](Broker-Setup#write-access-to-shared-topics).
