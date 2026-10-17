How you use, open and rename MineQTT devices in the game, what each tab of the device screen shows, and what changes
for players who may not build.

## Using a device

A right-click *uses* a device that has a natural use:

- **Smart Lamp**: switches it on or off.
- **Smart Plug**: switches it on or off.
- **Wall Switch**: presses the button you hit.
- **Speaker**: switches its siren on or off.
- **Signal Beacon**: switches it on or off.
- **Smart Lock**: a right-click on the plate locks or unlocks it ([Smart Lock](Security-Devices#smart-lock)).
- **Alarm Panel**: opens its *Keypad* tab ([Alarm Panel](Security-Devices#alarm-panel)).

Every other block opens its screen on a right-click.

## Opening the device screen

- Sneak + right-click always opens the device screen. If you may not configure the device, the screen opens
  read-only.
- If you hold a block while sneaking, you place that block against the device instead, as against a chest.
- The [Configurator](Configurator) opens a device's screen from up to 16 blocks away.

## Renaming with a name tag

Use a name tag with a name on a device to rename it.

- The slug and topics follow the new name, as when you edit the name field on the *General* tab.
- The name tag is not used up.
- The action bar shows the new name and the new state topic.
- Renaming needs the right to configure the device.

## Device screen tabs

Each device shows the tabs that fit its type:

| Tab | What it holds |
|---|---|
| *General* | The device's name. On lamps, outputs, plugs and Signal Beacons also its [group](Wires-and-Groups#the-group-page). The device's [room](Rooms#checking-a-devices-area). |
| *Keypad* | Only on the Alarm Panel, as its first tab. See [Alarm Panel](Security-Devices#alarm-panel). |
| *Controls* | The device's live values and controls, e.g. a timer's *Trigger now* or the Presence Sensor's *Mobs* filter. |
| *Home Assistant* | Only on blocks that can follow or switch Home Assistant, right after *Controls*. See [Binding Blocks](Binding-Blocks#home-assistant-tab). |
| *Schedule* | Only on the Cron Timer. See [Timers](Timers#cron-timer). |
| *Advanced* | The [Raw Link](Raw-Links#setting-a-raw-link) and the **Links** button for [wires](Wires-and-Groups#listing-and-removing-wires). |
| *Access* | The owner and the access mode. See [Access tab](#access-tab). |
| *Diagnostics* | Health, message counters and legacy items. See [Diagnostics tab](#diagnostics-tab). |

## Access tab

The *Access* tab shows who owns the device and its access mode:

| Access mode | Who may use it | Who may configure it |
|---|---|---|
| *private* | Only the owner and operators | Only the owner and operators |
| *claim* | Also the players the land claim at the device trusts | Also the players the land claim at the device trusts |
| *public* | Anyone | The claim decides |

- Without a claim mod such as Flan, *claim* means everyone.
- Only the owner or an operator may change the mode.
- A device placed without an owner (by a command or a structure) can be made yours with *Make mine*. Anyone who may
  configure the device may press it.

The same by command: `/mineqtt devices access` and `/mineqtt devices claim` ([Device commands](Commands#device-commands)).

## Diagnostics tab

The *Diagnostics* tab shows:

- Whether the device is online, faulted or not running. A faulted device has a *Retry* button.
- Its UUID, with a copy button.
- The last MQTT message it received and the last one it sent: age, size and payload. Only players who may configure
  the device see the payload.
- How many messages it received, dropped and sent since the server started.

A device that still holds the items of its old configuration slots (topic papers, payload papers, spawn eggs) has an
*Eject* button here. It puts the items into your inventory. Breaking the device drops them as well. See
[Device slots](Upgrading-from-v1#device-slots).

## Adventure mode

A player who may not build only *uses* MineQTT blocks. This covers adventure mode, spectator mode and mods that take
the ability to build away. It applies to operators and to the device's owner too, as vanilla lets no one break blocks
in adventure mode.

What still works:

- A right-click switches a lamp or a plug and presses the Wall Switch, as far as the device's access mode allows.
- The Alarm Panel opens its *Keypad* tab, so players arm and disarm it as far as its access mode allows.
- The device screen shows its *Controls* tab alone, without the device's topics, owner or diagnostics. The settings
  there are read-only, but a timer's *Trigger now* still works.
- The Configurator works within reach only: there it opens the *Controls* tab, as sneak + right-click does. That
  screen stays open only while the player stays within reach.
- The [Bridge Console](Bridge-Console) opens read-only, without its actions and without its device and group lists.

What is refused (the action bar says why):

- A device without controls (the Redstone Input).
- Name tags and renamed paper.
- The Configurator's *Link*, *Group* and *Copy-Paste* modes, and its reach from afar.

A screen that is open when the game mode changes is rebuilt for the new mode, or closed.
