The Configurator (formerly the Cyberdeck; same item id) is MineQTT's handheld tool. It opens device screens from afar,
wires, groups and copies devices, binds blocks to Home Assistant, makes rooms, and holds the explorer.

## Basics

- **Right-click a device** to open its screen from up to 16 blocks away, e.g. a ceiling lamp. The screen stays open
  while you hold the Configurator and stay within that range.
- Blocks that are not devices open from close by only.
- **Right-click pointing at nothing** to open the [explorer](#explorer) on its *Devices* tab.
- **Sneak + right-click into the air** to step to the next [mode](#modes).

Players who may not build use the Configurator within reach only; see [Adventure mode](Using-Devices#adventure-mode).

## Modes

Sneak + right-click into the air steps through the modes in this order:

| Mode | A click on a device… |
|---|---|
| [*Configure*](#configure-mode) | opens its screen |
| [*Link*](#link-mode) | wires it to another device |
| [*Group*](#group-mode) | puts it into a group with other devices of its type |
| [*Copy-Paste*](#copy-paste-mode) | copies its settings onto others of its type |
| [*Bind*](#bind-mode) | opens its *Home Assistant* tab with the entity picker |
| [*Room*](#room-mode) | picks a corner of a room |

## Configure mode

A right-click opens the screen of the device you point at, from up to 16 blocks away, as described in
[Basics](#basics).

## Link mode

Link mode makes a [wire](Wires-and-Groups#wires): it connects one device to another on the server, without the
broker. It does what `/mineqtt wires` does.

1. Click the device that drives, e.g. a Redstone Input.
2. Click the device it drives, e.g. a lamp, an output or any lamp of a group.
3. A picker lists every pair of ports that fit. The likely pair comes first and is selected, e.g. an input's
   `powered` into a lamp's `state`. Pick the mapping: *follows*, *inverted* or *toggles*.
4. Press *Link*. The action bar names the new wire: "Linked Garage Input.powered → Porch Lamp.state".

- A following or inverted wire sets the target to the source's current value at once. A toggling wire waits for the
  next press or switch-on.
- To remove a wire, make the same two clicks again: the picker then offers *Unlink*.
- To stop linking, click the first device again, or click into the air.
- Sneak + right-click in Link mode opens the device's screen.

Who may link which devices: [Making a wire](Wires-and-Groups#making-a-wire).

## Group mode

Group mode puts devices of one type into one [group](Wires-and-Groups#groups).

1. Click a lamp (or an output).
2. Click another one. It joins the first one's group and takes over the group's state.
   - If the first device is in no group yet, a prompt asks for the name of a new group. Both devices then make that
     group, the second with the first one's state.
3. The first device stays picked, so each further click adds another device.
4. To stop, click the first device again, or click into the air.

Who may join which group: [Group rules](Wires-and-Groups#group-rules).

## Copy-Paste mode

Copy-Paste mode copies one device's settings onto other devices of its type.

1. Click the device to copy.
2. Click each device to paste onto. The action bar counts what changed.
3. To empty the clipboard, click the copied device again, or click into the air.

What it copies:

- The [Raw Link](Raw-Links): channel, private channel or typed topic, retain, QoS and payloads. A device without a Raw
  Link copies none, so the target keeps its own.
- The type's settings, e.g. an output's mode and power-on behaviour, or a presence sensor's detection.
- The Home Assistant exposure.
- The access mode.
- A Home Assistant binding; see [Binding by command](Binding-Blocks#binding-by-command).

It never copies the name, the state, the group, the wires or the [room](Rooms).

Every setting is checked for you as if you changed it on the target's screen:

- Without the right to expose devices or to change the access mode, those two settings are refused and listed in
  chat.
- A typed topic must be one you may use.

## Bind mode

Click a block, also from up to 16 blocks away: its *Home Assistant* tab opens with the entity picker. On a Wall Switch
it asks Left or Right first. See [Bind mode](Binding-Blocks#bind-mode).

## Room mode

Room mode makes and edits [rooms](Rooms).

To make a room:

1. Click one corner block, then the opposite one, up to the Configurator's 16 blocks away.
2. A prompt shows the box's size and asks for the room's name. It suggests names: the rooms you see but do not own,
   and, for players who may bind devices to Home Assistant, up to 16 of Home Assistant's area names.
3. Operators and holders of `mineqtt:rooms.admin` also get a toggle between *Your devices* and *Everyone's devices*.

Which clicks pick a corner:

- Within hand reach, an ordinary click uses doors, chests, levers and other blocks as with any item, also while a
  first corner waits.
- A block that does nothing with the click becomes the corner, and so does a device.
- A block with a use of its own becomes a corner when you click it from beyond reach.

More:

- Sneak + right-click on a block of one of your rooms, within hand reach, offers *Rename* and *Remove*.
- Clicking into the air cancels.
- While you hold the Configurator in Room mode, particles only you see outline the box you are making (white) and up
  to four rooms nearby: yours cyan, rooms for everyone green, others grey.
- Refusals show in the action bar: too large, too many rooms, no right to build at a corner, adventure mode. The
  first corner stays picked.

The rules for rooms are on the [Rooms](Rooms#room-rules) page.

## Explorer

Right-click with the Configurator while pointing at nothing to open the explorer. Its tabs:

- *Devices*: your devices, by room. See [Explorer Devices tab](#explorer-devices-tab).
- *Settings*.
- *Traffic* (formerly *Explorer*): listen and see the topics' messages.
- *Publish*: publish a message, e.g. light JSON.

Which topics you may listen to and publish on is set by the server; see [Topic access](Configuration#topic-access).

- The explorer no longer keeps anything on the item. Whether you listen is kept by the server: it resumes when you
  rejoin, until the server restarts.
- Its topic slots give their items back when the screen closes.
- An old Cyberdeck gives back the items its slots held the first time you carry it.

## Explorer Devices tab

**What it lists**

- Your own devices. An operator who may build sees every device; a player who may not build sees none. Other
  players' devices are never listed, not even public ones.
- Operators also see the device groups.
- Search by name, slug, model or type.
- Pages of 50.
- Grouped by [room](Rooms): rooms by name, then the devices in no room. Inside each, sorted by name.
- The room button next to the search filters by one room. *All rooms* shows every one.
- The page follows the devices every 2 s.

**Each row** shows the device's name, its model, whether it is online (or without broker, queueing while unloaded,
unavailable, faulted, of an unknown type), up to three of its values, and how far away it is in which direction. The
slug, the place and the fault show on hover.

**Buttons.** Click a device to select it:

- *Use* does what a right-click on it does, e.g. it switches a lamp, from anywhere. A lamp in an unloaded chunk queues
  it and switches when the chunk loads; a sensor there is refused.
- *Locate* marks it with particles only you see for 5 s when it is within 128 blocks. Otherwise it says how far away
  the device is and in which direction.
- *Open* opens its screen within 16 blocks.

**Room headers** have *All on* and *All off*. They switch your lamps, plugs and outputs in that room, at most 64, once
a second; timers stay as they are. This is what `/mineqtt rooms switch` does.

No button ever reaches another player's device.

**The *You* row** starts the first page:

- On hover: what the server shares about you. For an operator the hover also lists which players share their presence.
- Buttons *Presence*, *All* (only where the server shares full data) and *Off*: the same choices as
  `/mineqtt privacy share` ([Choosing what you share](Privacy-and-Presence#choosing-what-you-share)). The choice you
  made shows pressed.
