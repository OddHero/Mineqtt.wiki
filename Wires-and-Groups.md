Wires connect one device's port to another device's port on the server, without the broker. Groups let devices of one
type share one state.

## Wires

A wire connects a port of one device to a port of another device or of a [group](#groups), e.g. a Redstone Input's
`powered` into a lamp's `state`.

- A wire works on the server alone, without the broker.
- Copied devices keep the wires between them; see [Copies and Instances](Copies-and-Instances#wires-in-a-copy).
- An unloaded lamp or output gets the wire's value when its chunk loads.
- Each wire has a mapping:

| Mapping (Configurator) | Mapping (command) | Effect |
|---|---|---|
| *follows* | `follow` | The target follows the source. |
| *inverted* | `invert` | The target takes the opposite of the source. |
| *toggles* | `pulse_toggle` | Each press or switch-on of the source toggles the target. |

- A wire made by command without a mapping follows (an event toggles).
- A following or inverted wire sets its target to the source's current value when it is made. A toggling wire waits
  for the next press or switch-on.

## Making a wire

There are two ways:

- **In the game:** the Configurator's [Link mode](Configurator#link-mode).
- **By command:** `/mineqtt wires add <from> <to> [follow|invert|pulse_toggle]`, for example
  `/mineqtt wires add garage_input.powered group.porch_lamps.state`. A port is `<device>.<port>` or
  `group.<group>.<port>`. See [Group and wire commands](Commands#group-and-wire-commands).

Who may make a wire:

- Both devices must be ones you may configure. For a wire into a group, that means every lamp of the group.
- You may own `limits.maxWiresPerPlayer` wires (default 256, 0 is unlimited; see [Limits](Configuration#limits)).
  Configurator links and `/mineqtt wires add` count for the player who makes them. Wires made from the console or a
  command block count for nobody.

## Listing and removing wires

**The Links button.** The **Links** button at the foot of a device's *Advanced* tab lists the device's wires: from it,
to it and into its group, with the port at each end. Hover a wire to see its mapping and group.

- The × next to a wire removes it. Anyone who may configure the device may do this, so you can always cut a wire to or
  from your device.
- A wire into the device's group drives the other lamps too. So only someone who may configure its source or every
  lamp of the group may remove it. To unhook just your lamp, take it out of the group.

**Other ways:**

- In [Link mode](Configurator#link-mode), the same two clicks that made a wire offer *Unlink*.
- `/mineqtt wires list [<device> | group.<group>]` lists the wires with their ids. `/mineqtt wires remove <id>` takes
  an id, or enough of its start.

## Groups

- Devices of one type in a group share a state.
- A command on `…/group/<slug>/set` reaches every member. The group's state is on `…/group/<slug>` (see
  [Topics](Devices#topics)).
- Home Assistant shows one entity for the group and hides its members, unless the group shows them (see
  [The group page](#the-group-page)). Which groups Home Assistant discovers: [Exposing a
  device](Home-Assistant#exposing-a-device).
- Only lamps, outputs, plugs and Signal Beacons can be grouped.

You make and change groups in three ways:

- The Configurator's [Group mode](Configurator#group-mode).
- The group page on the device screen.
- `/mineqtt group` ([Group and wire commands](Commands#group-and-wire-commands)), which does everything the group page
  does.

## The group page

On a lamp's, an output's, a plug's or a Signal Beacon's *General* tab, the group is a button. It opens the group page:

- **Name:** edit it and press *Rename*. The slug and topics follow, and Home Assistant keeps the device.
- How many devices the group holds, and its topic.
- *Leave*: takes the device out of the group.
- *Members: hidden/shown*: whether Home Assistant also discovers each member as a device of its own. Needs the right to
  expose devices.
- *Join a group*: lists the groups of the device's type that you may join.

When the device is in no group, the name field names a new group and *Create* makes it with the device.

## Group rules

- Groups have no owner. Joining a group needs the right to configure every device in it.
- Renaming a group and showing its members also need the right to configure every device in it.
- A group whose devices are all gone takes no new device.
- A group made from a v1 topic takes a device only when that device's owner may use the topic.
- A device that moves to another group leaves its old one.
- A group left without devices is removed, whether its devices moved away or its last block was broken.
