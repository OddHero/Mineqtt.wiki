A room is a named box of blocks. Every device inside it suggests the room's name to Home Assistant as its area, so
your Minecraft kitchen lamps land in the *Kitchen* area.

## What a room is

- A named box of blocks in one dimension.
- Every device inside it suggests the room's name to Home Assistant as its area (`suggested_area`).
- A room applies to its owner's devices.
- A **room for everyone** applies to every device inside it. Operators and holders of `mineqtt:rooms.admin` make one
  with `for-all`, and every room made from the console or RCON is one.
- When rooms overlap, the smallest room that applies wins (a pantry inside the kitchen). On a tie, the older room wins.
- A [group](Wires-and-Groups#groups) suggests a room when all of its devices are in that room.

## Making a room

- Use the Configurator's [Room mode](Configurator#room-mode), or `/mineqtt rooms`
  ([Room commands](Commands#room-commands)).
- Any player who may build at both corners can make a room.
- By command, a name with spaces needs quotes before the corners: `/mineqtt rooms create "Living Room" 0 64 0 5 67 5`.

## Room rules

| Rule | Limit |
|---|---|
| Longest side | `rooms.maxSize` blocks, both corners included (default 128, 8-512) |
| Rooms per player | `limits.maxRoomsPerPlayer` (default 16, 0 = unlimited). Operators are not limited. |
| Rooms per world | 512 |
| Name | 1 to 32 characters, unique per owner, ignoring case |

- A device's *General* tab shows its room.
- Only a room's owner or an operator renames, resizes or removes it, and never in adventure or spectator mode.
- Renaming or resizing a room for everyone needs the right that making it needed, also for its owner.
- Copy-Paste copies no room.

The config keys are described in [Configuration](Configuration#rooms) and [Limits](Configuration#limits).

## Home Assistant areas

- Home Assistant creates an area that does not exist yet.
- It reuses an area whose name differs only in case: `kitchen` lands in *Kitchen*.
- With the catalog blueprint running ([Set up Home Assistant](Mirror-Your-House#set-up-home-assistant)), a room named
  like one of Home Assistant's areas, case and spaces ignored, suggests the area in Home Assistant's own spelling. For
  example, `living room` or `livingroom` suggests *Living Room*. This applies from the device's next refresh on.
- The room prompt suggests up to 16 area names to players who may bind devices to Home Assistant.

## Devices Home Assistant already knows

Home Assistant applies a suggested area when it creates a device. A device that Home Assistant already knew keeps
its area when a room comes, moves, is renamed or goes. MineQTT republishes the device with the new suggestion, but you
change the area in Home Assistant.

The two tested Home Assistant versions differ:

| Case | 2026.10 | 2025.2 |
|---|---|---|
| A new device | Gets the room's area (created if missing) | The same |
| A known device without an area, now in a room | Keeps no area | Moves into the room's area |
| A device with an area | Keeps it | Keeps it |
| A device hidden and exposed again | Gets its old area back | Gets the current room's area |

## Checking a device's area

- The *General* tab shows the room with a `*` when the area Home Assistant was first told differs from the room (case
  and spaces ignored).
- On hover it says which area that was, or that the device was first discovered without an area.
- The tab never claims what Home Assistant did, so check the area in Home Assistant.
