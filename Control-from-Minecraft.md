With control on, using a mirrored block asks Home Assistant to change the real entity. A Redstone Input and the Wall Switch's buttons can also switch entities as triggers. This page explains requests, rates and the loop protection. First [bind the block](Binding-Blocks).

## Turning control on

- Turn control on with the switch on the block's [Home Assistant tab](Binding-Blocks#home-assistant-tab), or with `/mineqtt devices setting <device> twin.control true`.
- It needs `mineqtt:twin.control`. The owner's permission counts at the time of use.
- From then on, using a mirrored block asks Home Assistant to change the entity instead of changing the block. "Using" means a right-click, its *Controls* tab, a command or a [wire](Wires-and-Groups#wires).

> **Note:** Anyone who may use the block switches the real entity. The Home Assistant tab names the block's [access mode](Using-Devices#access-tab).

## How a request works

1. You use the block. MineQTT sends a request to `mineqtt/<bridgeId>/bridge/ha_request`.
2. A faint sparkle shows that the request waits, for at most 5 s. After that the block reports "no change from Home Assistant".
3. The block changes when Home Assistant reports the change. The block's state only ever comes from statestream; Home Assistant's answers only end the wait and explain refusals.

What a right-click sends:

| The entity's value | A right-click sends |
|---|---|
| Live | The opposite, e.g. `turn_off` when the light is on |
| Only retained | A `toggle` |
| Unavailable | Nothing; the action bar says why |

- A wire that asks for what the entity already shows sends nothing.
- A Redstone Output sets numbers back through the entity's range and step: `set_value`, a fan's percentage, a cover's position, a light's brightness. It sets option lists by index.
- Sensors, binary sensors, counters and a climate's temperature are read-only, and so is the Display Panel.
- Requests are never sent late. While the broker is down a click is refused: "not sent: the bridge is offline".

## Rates

| Limit | Value |
|---|---|
| Per block | 4 requests a second |
| Per player | 4 requests a second |
| Per server | `twin.maxRequestsPerSecond` (20) |

What happens over a rate:

| Request | Over a rate |
|---|---|
| A state the world asked for (a redstone edge's on or off, a wire's value) | Waits. The newest is sent as soon as the rate allows, so Home Assistant ends as the world left it |
| A brightness or colour dragged on the *Controls* tab | Held. The newest one is sent at the rate |
| A player's switch, a toggle, a press | Refused |

Refused requests are counted per block (in `devices info`, the status line and the Home Assistant tab's health line) and logged once per burst.

## Control paused

- A block that the world (a lever, a wire, a redstone loop) makes send, or try to send, more than 8 requests within 10 s has its control paused.
- You see *Control paused* and red particles. The log gets a warning and the block's owner a notice.
- It stays paused until someone who may configure the block resumes it, in one of these ways:
  - *Resume* on the Home Assistant tab;
  - `/mineqtt devices bind <device> resume`;
  - `/mineqtt devices setting <device> twin.resume press`.
- A player's own clicks never pause a block: the rates cap them.

## Triggers

A Redstone Input and the Wall Switch's buttons can switch an entity without mirroring one. Bind them on the Home Assistant tab, with [Bind mode](Binding-Blocks#bind-mode) or [by command](Binding-Blocks#binding-by-command).

### Redstone Input (`twin.target`)

It switches an entity on its edges:

| Edge | Does |
|---|---|
| Rising | Turns it on, opens a cover, activates a scene or script, or presses a button |
| Falling | Turns it off or closes the cover; nothing for a scene, script or button |

### Wall Switch (`twin.left`, `twin.right`)

Each button switches one entity.

- A press activates a scene or script, presses a button, or toggles a light, switch, input_boolean or fan.
- Double presses and holds are not bound yet.

### Trigger rules

- The control blueprint and the *MineQTT control* label decide, as for any request.
- An edge sends nothing when the entity already shows it.
- Requests from triggers name no player in Home Assistant's logbook: "by a redstone signal".
- A trigger whose entity Home Assistant no longer shares (its label removed while the catalog runs) is not switched. The block shows *Not shared* and logs one warning. It heals when the entity is labelled again.
- The Wall Switch's `left` and `right` events (with the gesture) also travel over wires. A wire from them fires on every gesture of that button (a press, a double press and a hold), unlike a wire from `press`.

## Loops and what may send requests

Every change in the game remembers what started it. Only a chain that a player or the world started may send a request:

| Started by | Example | May send a request |
|---|---|---|
| A player | a right-click, the Controls tab, `/mineqtt devices set` | yes |
| The world | a lever, a pressure plate, a redstone clock, a wire from them | yes |
| Home Assistant's state | a mirrored block changing because the entity changed, and everything it powers in the same tick | no |
| A Home Assistant command | a device's `/set` topic, and wires from that device | no |
| A raw topic | a Raw Link, and what a Block Placer reports on its out-ports after a raw message | no |
| A server start or chunk load | power-on behaviour, a queued command landing | no |

This means:

- A mirrored block cannot echo Home Assistant's state back.
- A Home Assistant automation that switches a plain MineQTT block wired to a mirrored one does not bounce back.
- A restart never switches a real device.
- Anyone who may publish on `mineqtt/shared/#` cannot switch an owner's real light through a wireless link.
- A wire from one mirrored block to another (real light A → real light B) never switches B in Home Assistant. Link them in Home Assistant instead.

A refused attempt is counted (`/mineqtt status`: `dropped: 1 root`) and logged once per block.

## Delayed redstone

The rule cannot see delayed redstone:

- A repeater, observer, comparator or any scheduled tick that reacts to a mirrored block a tick later starts a new chain. That chain counts as the world's.
- So does a Home Assistant automation that writes a raw topic.
- Such a chain may send requests. A mirrored Output driving a Redstone Input that targets the same entity through a repeater makes a real loop.

The [rates](#rates) bound such a loop, and the [pause](#control-paused) after more than 8 requests in 10 s ends it, with a warning naming the entity. To fix it, take the repeater out and resume the block.
