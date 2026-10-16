The Block Observer reports the block in front of it. The Block Placer places a block in front of it and clears it again. Both are devices, with Home Assistant entities and a [Raw Link](Raw-Links). Their server settings are under [Block Placer and Block Observer](Configuration#block-placer-and-block-observer). The Container Observer and the Entity Observer have a page of their own: [Container and Entity Observer](Container-and-Entity-Observer).

## Block Observer

Formerly the Block Sensor. It watches the block at its observer face. Place it like a vanilla observer, in any of the six directions.

**State**

- `block` (the block's id)
- `properties` (the block state's properties)
- `signal` (the block's comparator level, 0-15)
- `change_on`
- `payload`
- `location`

**Settings**

- `change_on` (`/set/change_on`):
  - `state` (default): any property change counts.
  - `block`: only another block counts.
- `payload`: what the Raw Link sends; see [Block Observer payloads](#block-observer-payloads).

**Home Assistant**

- The block shows as a sensor, with its properties as attributes.
- The comparator level (`signal`).
- A `changed` event, e.g. `{"event_type":"changed","block":"minecraft:oak_stairs"}`, at most 2 a second.

**Behaviour**

- The state is published at most once a second.
- Its Raw Link sends what `payload` names on every change, never retained.
- It never loads the chunk in front.

## Block Observer payloads

The Block Observer's Raw Link sends the payload its `payload` setting names, on every change of the block in front:

| `payload` | Raw Link payload |
|---|---|
| `full` (default) | JSON with the id, display name, state properties, position, dimension and block entity data |
| `block_id` | The registry name, e.g. `minecraft:stone` |
| `name` | The display name, e.g. `Stone`, in the server's language |
| `properties` | The state properties as JSON, e.g. `{"facing":"north","powered":"true"}`; `{}` for a block without properties |

A `full` payload (the position is the watched block's position):

```json
{
  "id": "minecraft:stone",
  "name": "Stone",
  "properties": {},
  "position": {
    "x": 10,
    "y": 64,
    "z": 20
  },
  "dimension": "minecraft:overworld",
  "block_entity": null
}
```

**Block entity data**

- `block_entity` is `null` unless both are true:
  - the server sets `blockObserver.exportBlockEntityData`, and
  - the observer and its target share one land claim. Without a claim mod this is always the case.
- Block entity data never reaches Home Assistant.
- Data longer than 16 KiB is left out as `"block_entity":null,"truncated":true`.

**When it sends**

- In `full`, the payload is also compared every 10 ticks. A chest's changed contents go out without replacing the chest.
- Data the server stops allowing leaves at the next comparison.
- The first look after placing sends the payload too.
- So does a change of the `payload` setting.

## Block Placer

Formerly the Block Emitter. It places its `block` in front (`place`) and clears it again (`clear`).

> **Note:** It needs `blockPlacer.enabled`, which is off by default. While it is off, a placer listens on nothing and answers every action with "disabled". On a dedicated server only operators configure it, unless `blockPlacer.playersMayConfigure` allows players.

**State**

- `block` (a setting)
- `placed`
- `last_result`
- `choices`: the blocks in the container behind it and the block it is set to ([Choosing from the container](#choosing-from-the-container))
- `location`

**Ways to place and clear**

- Home Assistant's select of blocks, with *Place* and *Clear* buttons.
- The *Controls* tab.
- `/mineqtt devices action <placer> place`
- Its Raw Link, which takes:
  - `place`, `ON` or `true`
  - `clear`, `OFF` or `false`
  - a block to set and place, as `minecraft:redstone_lamp[lit=true]` or `{"id":"minecraft:white_wool"}` (with `"properties"`)

**Behaviour**

- At most 4 actions a second.
- A retained message never builds.
- `last_result` says what happened, or why not.

## What a Block Placer places

- Any block in the container behind it, while placing costs the item (`blockPlacer.consumeItems`) and `blockPlacer.containerUnlocks` is on (both are by default). Put stone or planks into the chest and the placer can build them.
- Otherwise only blocks in the block tag `#mineqtt:placeable`. By default these are the wool, concrete and terracotta colours, glass and stained glass, the redstone lamp and the sea lantern (68 blocks).
- A datapack extends the tag with `data/mineqtt/tags/block/placeable.json`, e.g. `{"values":["minecraft:oak_planks"]}`. After `/reload`, Home Assistant's select offers the new blocks.
- Whatever the tag or the container says, a placer never places:
  - a block with a block entity
  - a game master block
  - TNT
  - a block no tool breaks
  - a fluid, fire, air or a portal
  - a block of two parts, such as a door or a tall flower
  - a block without an item of its own, such as a piston head
- It refuses a block that cannot stand in front, such as a torch with no wall to hold it.
- It refuses NBT or block entity data, display names, and blocks given by their properties alone.
- A placement without properties takes the state a dispenser would place.

## Choosing from the container

Home Assistant's block select offers what the container behind the placer holds:

- The blocks of the block items in the container, read through the side the placer touches, and the block it is set to.
- The placer looks again every five seconds, and right after each place and clear.
- Without a container it may open, or with `consumeItems` off, the select offers the `#mineqtt:placeable` list.
- An empty container offers only the block it is set to, or the list when none is set.
- The placer reads the container only where it may also take from it: the same claim as the placer, or its owner online and allowed to open containers there. A neighbour's chest across a claim line stays private.
- The state's `choices` holds the same list, for automations.

## Where a Block Placer places

- Into a replaceable space in front (such as air or tall grass), or replacing its own block.
- Inside the world border and outside spawn protection, both judged for its owner.
- Across a claim line (with a claim mod such as Flan), only while its owner is online and may build there.
- It acts only on loaded chunks and never loads one. While the space in front is not loaded it answers "the space in front is not loaded".
- Each action, refused ones included, counts against the 4 a second.

**Clearing**

- It clears only the block it placed itself, in any state of that block. A lamp it placed stays its own while redstone lights it.
- It clears without drops.
- It looks again right before it clears.
- A block a v1 Block Emitter placed is never cleared.

## Items and containers

With `blockPlacer.consumeItems` (the default) a placed block costs its item:

- The item comes from the container behind the placer and goes back there on clear.
- On clear, the item drops where the block stood when:
  - it does not fit,
  - the container's chunk is not loaded, or
  - the container lies across a claim line the placer may not reach.
- The container behind follows the same claim rule as the space in front: the same claim as the placer, or its owner online and allowed to open containers there. Otherwise placing answers "refused by the claim behind it".
- With `consumeItems`, while the container is not loaded, placing answers "the container behind it is not loaded".
