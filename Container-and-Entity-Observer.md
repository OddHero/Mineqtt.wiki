The Container Observer shows in Home Assistant what a chest, barrel, furnace or any other container holds. The Entity Observer reports the entity in front of it: its type, name, health and more. Both came with MineQTT 0.10.0. They are devices, with Home Assistant entities. The Block Observer, which watches a block, is on [Block Observer and Placer](Block-Observer-and-Placer#block-observer).

## Container Observer

Place it against a chest, barrel, furnace, hopper, shulker box or any other container. Its face points at the block you click.

**State**

- `container`: the container's block id, or the type id of a container entity such as a minecart with a chest
- `items`: each item id with its count, e.g. `{"minecraft:cobblestone":128}`; the 64 most numerous kinds
- `total`: the items in all
- `distinct`: the kinds of items
- `slots_used` and `slots_total`
- `fill`: how full it is, in percent
- `empty` and `full`
- `status`: `waiting`, `ok`, `no_container` or `claimed`
- `location`

**Home Assistant**

- The fill is the main sensor, with the items and their counts as attributes.
- *Items* (the total) and *Slots used*.
- *Empty* and *Full*, two binary sensors.
- The diagnostics *Status* and *Container*.
- The entities stay the same whatever the container holds.
- Without a container, every reading is unknown and *Status* is `no_container`.

**Behaviour**

- It looks into the container twice a second and sends changes at most once a second.
- It measures the fill as a comparator does: 0 % only when empty, 100 % only when full.
- A double chest counts as one container.
- It counts by item id only. Item names, enchantments and other details stay in the game.
- It has no settings, no *Controls* tab and no [Raw Link](Raw-Links).
- It never loads the chunk in front.

**Claims**

- With a claim mod such as Flan, it reads a container only in its own claim, or while its owner is online and may open containers there.
- This is the rule the Block Placer follows for the container behind it ([Items and containers](Block-Observer-and-Placer#items-and-containers)).
- Otherwise `status` is `claimed`: the container's id, and nothing it holds.

## Entity Observer

It reports the entity in front of its face: in a line straight out of it, or, with a spread, in an area. When you
place it, its face points at you, as a dispenser's does.

**State**

- `entity`: the nearest entity's type id, e.g. `minecraft:cow`; empty while nothing is there
- `present` and `count`
- `entity_name`: the entity's name, or its custom name
- `living`, `health` and `max_health`
- `distance`: blocks from the observer's face
- `details` (see [Entity details](#entity-details))
- `detect`, `range`, `spread` and `payload` (settings)
- `location`

**Settings**

- `detect` (`/set/detect`):
  - `all` (default): every entity.
  - `non_players`: every entity but players.
  - `mobs`: living entities that are not players, as the Presence Sensor counts mobs.
- `range` (`/set/range`): how many block spaces straight out of the face it watches, 1-8, default 1.
- `spread` (`/set/spread`, since 0.11.1): how many blocks the watched area reaches to each side of that line, 0-4,
  default 0 (the line alone). Spread 1 watches a 3 by 3 area, spread 4 a 9 by 9 one, each `range` blocks deep. An
  observer above a door facing down with range 3 and spread 1 sees anyone on the 3 by 3 porch below it.
- `payload`: what the Raw Link sends; see [Entity Observer payloads](#entity-observer-payloads).

**Home Assistant**

- The entity type is the main sensor. It reads `none` while nothing is there. The details are its attributes.
- *Present*, *Count*, *Name* and *Distance* (in m).
- *Health* and *Max health*. They read unknown for an entity that is not living, such as a minecart or a dropped item.
- A *Changed* event when another entity becomes the nearest or the last one leaves, e.g. `{"event_type":"changed","entity":"minecraft:cow"}`. `entity` is empty when none is left.
- The settings *Detect*, *Range*, *Spread* and *Payload*. *Payload* is disabled by default.

**Behaviour**

- It looks twice a second. The state goes out at most once a second, the *Changed* event at most twice a second.
- The nearest entity is the one it reports. `count` counts every entity in range.
- Spectators are never counted.
- It never loads a chunk. While the entities of any chunk its area touches are not loaded, it keeps what it saw last.

## Entity details

`details` holds only what the entity has:

| Key | For |
|---|---|
| `custom_name` | A name from a name tag |
| `baby` | A mob that can be a baby |
| `tamed`, `sitting` | A tameable animal; `tamed` says that it has an owner, never who |
| `armor` | A mob's armour points |
| `on_fire`, `invisible` | Every entity |
| `passengers`, `vehicle` | How many ride it, and what it rides |
| `color`, `sheared` | A sheep |
| `profession`, `level` | A villager |
| `item`, `item_count` | A dropped item |

Text is cut to 64 characters.

## Players in front

A player in front is counted, and shown as `minecraft:player`.

- Their name is shown only when they share everything: `/mineqtt privacy share full` on a server with `telemetry.players=FULL` ([Full sharing](Privacy-and-Presence#full-sharing)). A name at a fixed spot tells where the player is.
- Otherwise `entity_name` is the player type's name, *Player*.
- Never their health, distance, details, position or entity data.

## Entity Observer payloads

The Entity Observer's Raw Link sends the payload its `payload` setting names, whenever it changes:

| `payload` | Raw Link payload |
|---|---|
| `full` (default) | JSON with the state, the entity's position and dimension, and its entity data |
| `entity_id` | The type id, e.g. `minecraft:cow` |
| `name` | The name, e.g. `Cow` |
| `count` | The count, e.g. `2` |

A `full` payload for a cow, on a server with `entityObserver.exportEntityData` off:

```json
{
  "entity": "minecraft:cow",
  "name": "Cow",
  "present": true,
  "count": 1,
  "living": true,
  "health": 10.0,
  "max_health": 10.0,
  "distance": 1.5,
  "details": {
    "baby": false,
    "armor": 0,
    "on_fire": false,
    "invisible": false,
    "passengers": 0
  },
  "position": {
    "x": 10.5,
    "y": 64.0,
    "z": 21.73
  },
  "dimension": "minecraft:overworld",
  "entity_data": null
}
```

**Entity data**

- `entity_data` is the entity's saved data, as `/data get entity` shows it.
- It is there only while the server sets `entityObserver.exportEntityData` (on by default; see [Entity Observer](Configuration#entity-observer)).
- With a claim mod, only for an entity in the observer's own claim.
- It leaves out every UUID but the entity's own. An owner, a thrower or a player a mob is angry at never leaves the server.
- It also leaves out player head profiles and book authors.
- Data longer than 16 KiB is left out as `"entity_data":null,"truncated":true`.
- A player's payload never has entity data, a position or a distance.
- Entity data never reaches Home Assistant.
