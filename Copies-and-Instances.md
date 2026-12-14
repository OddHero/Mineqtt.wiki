What happens to MineQTT devices when a build is copied: with `/clone`, a structure block, a copied world, or a mod that copies chunks or whole levels. Since 0.12.0.

## What a copy keeps

| Part | In the copy |
|---|---|
| Settings (interval, message, colour, …) | Kept. They are stored in the block. |
| Access mode | Kept. |
| Raw Link | Kept, with the same channel or topic (but see [instance levels](#instance-levels)). |
| Wires between copied devices | Kept: the copies are wired to each other as the originals were. |
| Wires to a device that was not copied | Dropped. |
| Identity | New. A copy is a device of its own, named `<name> (copy)`. |
| Home Assistant binding | Kept, except in an [instance level](#instance-levels). |

## Wires in a copy

- Every device stores the wires it is the source of in its own block, so they travel with it.
- A copy is wired only to other copies in the same level, never to the originals.
- If the other end of a wire loads later (its chunk was not loaded yet, or the server restarted), the wire appears when it does.
- A wire whose other end was not copied into the same level is not made. `/mineqtt devices info <device>` lists it as *not copied*.
- Wires made before 0.12.0 are stored in their blocks the next time their devices are loaded. Copy a build only after it has been loaded once on 0.12.0.

## Instance levels

Some mods create a copy of a whole level while the server runs, for example one copy of an escape room for every group that plays it. MineQTT calls such a copy an *instance level*. It learns about them from the DynamicDimensions mod (1.1.0 or newer), which those mods use; without it, this section does not apply.

A level can be marked in two ways, and MineQTT acts on each:

| The level is | MineQTT then |
|---|---|
| an instance of another level | names its devices after the level, hides them from Home Assistant and the lists, and cleans up when the level is deleted |
| keeping to itself (isolated) | gives every Raw Link in it a topic of its own |

### Raw Links stay in their level

In an isolated level a Raw Link's topic gets the level in front of its name:

| Raw Link | Topic in the overworld | Topic in the level `escapeworlds:session/12` |
|---|---|---|
| channel `door` | `mineqtt/shared/door` | `mineqtt/shared/instances/escapeworlds/session/12/door` |
| private channel `door` | `<base>/<bridgeId>/raw/players/<owner>/door` | `<base>/<bridgeId>/raw/players/<owner>/instances/escapeworlds/session/12/door` |

- A lever in one copy switches the output in that copy only.
- Both forms are inside the default [allowed topics](Raw-Links#allowed-topics), so no config change is needed.
- The player who sets the link is told the topic it uses.
- An automation can follow one channel in every copy with a wildcard: `mineqtt/shared/instances/escapeworlds/session/+/door`.

### One topic for every copy

Sometimes every copy should reach the same real thing, such as a lamp in the classroom.

- `/mineqtt devices raw <device> scope global` gives that one Raw Link its plain topic back.
- `/mineqtt devices raw <device> scope level` is the default.
- You need the right to configure the device.
- The setting is by command only: the *Advanced* tab does not show it, and Copy-Paste with the Configurator does not carry it.

### Names and lists

- A device copied into an instance level is called `<name> [<level>]`, e.g. `Door [session 12]`.
- It is not exposed to Home Assistant and gets no Home Assistant binding.
- `/mineqtt devices list` leaves instance devices out and says how many there are. `/mineqtt devices list instances` shows them.
- The [Bridge Console](Bridge-Console) and the Configurator's explorer list them only for a player who stands in that level.
- `/mineqtt devices info <device>` shows the device's level, the device it is a copy of, and wires that wait or were not copied.

### What the broker sees

- `<base>/<bridgeId>/instances/<namespace>/<level path>` is a retained message while an instance level exists. It names the level it is a copy of, so an automation can tell which room a copy belongs to.
- It is cleared when the level is deleted.

### Cleanup

- When an instance level is deleted, MineQTT forgets its devices and wires.
- It clears the retained messages they published: device state, Raw Links and the instance message.
- A level deleted while the server was stopped is cleaned up at the next start.
- Devices of a level that is only unloaded are kept.

> **Note:** Retained Raw Link topics are cleared while the broker is connected. If the server stops with the broker unreachable right after a level was deleted, such a topic can stay on the broker.
