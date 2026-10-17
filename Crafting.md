Every MineQTT block and the Configurator can be crafted in survival, all behind one component, the **Network Chip**.

## Network Chip

- The Network Chip's recipe unlocks in the recipe book once you hold copper, redstone, quartz or an ender pearl.
- Every recipe that takes a chip unlocks once you hold one.
- Each [timer-cycle](#timer-cycle) recipe unlocks once you hold the timer it starts from.

## Recipes

Patterns list the crafting grid's rows from top to bottom, separated by `/`. A space or `_` is an empty slot.

| Output | Pattern | Key |
|---|---|---|
| Network Chip ×4 | `CRC / QEQ / CRC` | C copper ingot, R redstone, Q quartz, E ender pearl |
| Redstone Input (formerly Redstone Publisher) | `SOS / RNR / SSS` | S smooth stone, O observer, R redstone, N Network Chip |
| Redstone Output (formerly Redstone Emitter) | `STS / RNR / SSS` | S smooth stone, T redstone torch, R redstone, N Network Chip |
| Smart Plug | `ITI / RNR / ISI` | I iron ingot, T redstone torch, R redstone, N Network Chip, S smooth stone |
| Smart Lamp (formerly RGB LED) ×2 | `GGG / GLG / INI` | G glass, L redstone lamp, I iron ingot, N Network Chip |
| Presence Sensor (formerly Motion Sensor) | `SHS / ONO / SSS` | S smooth stone, H tripwire hook, O observer, N Network Chip |
| Climate Sensor (formerly Temperature Sensor) | `CDC / CNC / SSS` | C copper ingot, D daylight detector, N Network Chip, S smooth stone |
| Wall Switch (formerly Light Remote) | `B B / SNS` | B stone button, space empty, S smooth stone, N Network Chip (two rows) |
| Display Panel | `GGG / GNG / SRS` | G black stained glass pane, N Network Chip, S smooth stone, R redstone |
| Alarm Clock | `SCS / RNR / SSS` | S smooth stone, C clock, R redstone, N Network Chip |
| Block Observer (formerly Block Sensor) | `SOS / ONO / SSS` | S smooth stone, O observer, N Network Chip |
| Block Placer (formerly Block Emitter) | `SDS / RNR / SSS` | S smooth stone, D dispenser, R redstone, N Network Chip |
| Container Observer | `SCS / SNS / SSS` | S smooth stone, C comparator, N Network Chip |
| Entity Observer | `SGS / ONO / SSS` | S smooth stone, G spyglass, O observer, N Network Chip |
| Vibration Sensor | `SVS / SNS / SSS` | S smooth stone, V sculk sensor, N Network Chip |
| Speaker | `SBS / SNS / SSS` | S smooth stone, B note block, N Network Chip |
| Smart Lock | `_I_ / ITI / _N_` | _ empty, I iron ingot, T tripwire hook, N Network Chip |
| Alarm Panel | `BBB / IRI / _N_` | B stone button, I iron ingot, R redstone, _ empty, N Network Chip |
| Signal Beacon | `IGI / GRG / INI` | I iron ingot, G glass, R redstone, N Network Chip |
| Configurator (formerly Cyberdeck) | `_CA / _CN / S__` | _ empty, C copper ingot, A amethyst shard, N Network Chip, S stick |
| Bridge Console (formerly Terminal) | `IGI / NCN / III` | I iron ingot, G glass, N Network Chip, C comparator |

> **Note:** The letters mean different items in different recipes. In the Configurator, S is a stick, not smooth stone. In the Container Observer and the Bridge Console, C is a comparator, not a copper ingot. In the Speaker, B is a note block, not a stone button. In the Smart Lock, T is a tripwire hook, not a redstone torch. G is a spyglass in the Entity Observer and plain glass in the Signal Beacon.

## Timer cycle

The four [timers](Timers) cycle in the crafting grid. Put one timer alone in the grid to get the next one:

Alarm Clock → Daylight Timer → Cron Timer → Interval Timer → Alarm Clock

The [Recipes](#recipes) table lists the Alarm Clock; the other three timers come from this cycle. Each step unlocks once you hold the timer it starts from.

## Conversions

- A Humidity Sensor alone in the grid (or in a crafter) gives a Climate Sensor. That recipe unlocks once you hold one.
- A Static Publisher alone in the grid (or in a crafter) gives a Redstone Input, unlocked the same way.
- The Dynamic Publisher and the Topic Relay are retired: no recipe makes or uses them ([Retired blocks](Upgrading-from-v1#retired-blocks)).
