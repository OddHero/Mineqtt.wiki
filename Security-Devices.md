MineQTT's five security devices came with MineQTT 0.11.1. Each works alone, and wired together they make one alarm system that Home Assistant arms and disarms:

- The [Vibration Sensor](#vibration-sensor) hears what a sculk sensor hears.
- The [Speaker](#speaker) sounds a siren and shows announcements.
- The [Smart Lock](#smart-lock) locks a door, trapdoor, fence gate or container.
- The [Alarm Panel](#alarm-panel) is a keypad and Home Assistant's alarm panel.
- The [Signal Beacon](#signal-beacon) colours a beacon's beam.

[Secure Your Base](Secure-Your-Base) puts them together step by step. Their server settings are under [Speaker and Smart Lock](Configuration#speaker-and-smart-lock).

## Vibration Sensor

It hears what a sculk sensor hears within its range: footsteps, blocks placed or broken, doors, trapdoors and fence gates, chests and other containers, items landing, projectiles, mobs and more.

**State**

- `vibration`: on at a vibration, off `clear_delay` seconds after the last one
- `count`: the vibrations heard since it was placed
- `frequency`: the last vibration's frequency, 1-15, as a sculk sensor's comparator gives it
- `last_group`: the kind of the last vibration
- `last_event`: its game event, e.g. `minecraft:block_open`
- `last_source`: `world` (redstone, a piston, a fluid), `entity` (a mob, a dropped item, a minecart) or `player` (a player, their arrow, an item they threw, their mount)
- `last_distance`: in blocks; 0 for a player's
- `detect`, `range` and `clear_delay` (settings)
- `location`

**Settings**

- `detect` (`/set/detect`):
  - `all` (default): everything it hears.
  - `entities`: only what entities do, so redstone contraptions stay quiet.
  - `players`: only what players do.
  - `non_players`: everything but players.
- `range` (`/set/range`): 1-16 blocks, default 8.
- `clear_delay` (`/set/clear_delay`): 1-3600 seconds, default 10.

**Kinds of vibration**

| Kind | For example |
|---|---|
| `step` | Footsteps, swimming, flapping, gliding, landing |
| `projectile` | A projectile shot or landing |
| `item` | Eating, drinking, equipping, an instrument, a dropped item landing |
| `entity` | An entity hurt, dying, mounting, interacting or teleporting |
| `door` | A door, trapdoor or fence gate opening or closing |
| `container` | A chest, barrel or other container opening or closing |
| `block` | A block placed, broken or changed; buttons, levers, pressure plates, pistons, fluids |
| `other` | Explosions, lightning, and other mods' game events |

**Home Assistant**

- *Vibration*: a vibration binary sensor, the main entity.
- A *Vibration* event of the kinds above, with the `frequency`, the `game_event` and the `source`, e.g. `{"event_type":"door","frequency":10,"game_event":"minecraft:block_open","source":"player"}`.
- One device trigger per kind, for automations ("vibration door").
- *Frequency*, *Last event*, *Last distance* and *Vibrations* (the count).
- The settings *Detect*, *Range* and *Clear delay*.

**Behaviour**

- Wool between it and a vibration blocks it. Wool carpets and sneaking muffle it, as for a sculk sensor.
- It does not hear its own placing and breaking, nor a Speaker.
- It hears at most two vibrations a second. Each kind goes out at most once a second; *Vibrations* counts every one.
- A comparator reads the last frequency while `vibration` is on.
- Its [Raw Link](Raw-Links) sends each vibration's frequency, never retained.
- A player's vibration is anonymous: `source` is `player`, never their name, UUID, position or distance.
- **Wires:** its `vibration` and each kind (`door`, `step`, …) are ports. Wire `vibration` into a Speaker's `state` or a lamp's `state`, or one kind into an [Alarm Panel](#alarm-panel).

## Speaker

Home Assistant's voice in the world: a siren and short announcements for the players nearby.

**State**

- `state`: `ON` while it sounds
- `tone`: `alarm`, `chime` (default), `doorbell`, `beep` or `bell`
- `volume`: 0-100 %, default 100
- `duration`: 1-600 seconds, default 30
- `range`: 1-48 blocks, default 16
- `duration_left`: seconds left, 0 while off
- `last_announcement` and `last_result`
- `location`

**Commands**

- `{"state":"ON"}` sounds it for its `duration`. `OFF` stops it, `TOGGLE` switches it.
- With the same command: `"tone":"alarm"`, `"duration":60`, and `"volume_level":0.5` (0-1, as Home Assistant sends it) or `"volume":50` (percent). A tone and a volume become its settings; a duration counts for this run only.
- `ON` while it sounds starts the countdown again.
- A right-click switches it.
- A rising redstone signal starts it for its `duration`. The signal going off does nothing.
- An announcement comes from `/set/announce` with a text, Home Assistant's *Announcement*, a wire into `announce`, or `/mineqtt devices action <speaker> announce <text>`; see [Announcements](#announcements).

**Tones**

| Tone | Sound |
|---|---|
| `alarm` | A high and a low note in turn, four a second |
| `chime` | Three rising chime notes, every two seconds |
| `doorbell` | Ding-dong on a bell, every two seconds |
| `beep` | One short beep a second |
| `bell` | The village bell, every one and a half seconds |

The tones are note block sounds and the village bell.

**Home Assistant**

- A siren, the main entity, with the five tones, a duration and a volume. `siren.turn_on` with a tone, a duration and a volume works as for any siren.
- *Announcement*, a notify entity.
- The settings *Tone*, *Volume*, *Duration* and *Range*.
- *Time left*, *Last announcement*, and the diagnostic *Last result*.

**Behaviour**

- It carries as far as its `range` at full volume, and never farther than the server's `speaker.maxRange` (default 32). The smaller of the two counts.
- It plays at most four sounds a second, under each player's *Jukebox/Note Blocks* volume.
- *Time left* goes out every 10 seconds; wires see every second.
- It stops when its chunk unloads, and is off when the chunk loads again. A Home Assistant command to an unloaded Speaker is dropped.
- Claims do not stop it, as they do not stop a note block or a bell.
- It has no Raw Link.
- **Wires:** its `state` is a port both ways. A Redstone Input's `powered`, a Vibration Sensor's `vibration` or an Alarm Panel's `triggered` into its `state` sounds it. Its `state` switches lamps and outputs in turn.

## Announcements

A Speaker shows a short text to the players within its range, in the action bar behind its name: `[Front Gate] Dinner is ready`.

- Only while the server allows it: `speaker.allowAnnouncements` is off by default ([Configuration](Configuration#speaker-and-smart-lock)). Then every announcement is refused, and *Last result* says so.
- `speaker.announceInChat` shows them in the chat instead.
- The text is plain: formatting codes and control characters are removed, and it is cut to 120 characters.
- Each Speaker shows two at once, then one every two seconds.
- *Last announcement* is the last text shown. *Last result* is `announced`, or why not.
- No one learns who saw it or how many did.

## Smart Lock

A small keypad plate that locks a door, trapdoor, fence gate or container (a chest, barrel, shulker box, furnace, hopper, dispenser and the like) against other players' hands.

**Placing**

- Right-click the door or container with the Smart Lock. The target does not open.
- The plate sits on the face you clicked, or on the nearest free face, and aims at the target.
- Double doors and double chests lock as a pair, also when the second half comes later.
- One lock per target. A container locked otherwise (by a map maker's lock) refuses it, and so does a spot where you may not build.

**State**

- `locked`: true or false
- `state`: `locked`, `unlocked`, `open` (while a door of the target stands open) or `jammed` (locked without a target)
- `relock`: seconds after an unlock until it locks again, 0-3600, 0 (off) by default
- `attempts`: the attempts since it was placed
- `target`: the target's block id
- `paired`
- `status`: `ok`, `no_target` or `target_missing`
- `location`

**Commands**

- `{"locked":false}`, or `/set/locked` with `true`, `false`, `LOCK`, `UNLOCK` or `TOGGLE`.
- `/mineqtt devices action <lock> unlock`, `lock` or `toggle`.
- A right-click on the plate locks or unlocks it, for those who may use it. Its light shows red when locked, green when unlocked.

**Who gets in**

- A new lock is locked and *private*: only its owner opens the target.
- Its access mode lets more players in: *claim* for the players a claim trusts, *public* for everybody ([Access tab](Using-Devices#access-tab)).
- Operators pass too, unless the server turns off `smartLock.opsBypass` ([Configuration](Configuration#speaker-and-smart-lock)).
- Anybody else gets vanilla's "is locked" message. A locked container also carries vanilla's own lock.

**Home Assistant**

- A lock, the main entity: locked, unlocked, open or jammed, with lock and unlock. It has no Open button.
- An *Attempt* event, e.g. `{"event_type":"attempt","method":"hand","target":"door"}`:
  - `method`: `hand` (a player without access tried the target), `plate` (they tried the plate), `redstone` or `other` (a signal, a mob or a wind charge opened it, and the lock shut it again).
  - `target`: `door`, `trapdoor`, `fence_gate`, `container` or `other`.
  - Never who.
- *Attempts*, the setting *Auto-relock*, and the diagnostics *Target* and *Status*.

**Behaviour**

- Locking closes the target. A locked door, trapdoor or gate that redstone, a mob or a wind charge opens is shut again the next tick.
- *Auto-relock* starts at an unlock. A second unlock does not restart it.
- Redstone at the plate itself does nothing, as anyone could place a lever beside it. Wire a switch to it instead.
- Only its owner, players who may configure it and operators break the plate. Breaking the target pops it.
- Hoppers and hopper minecarts pull nothing out of a locked container, nor out of either half of a locked double chest. They may still fill it, so a farm can feed locked storage.
- It stops hands and hoppers, not pistons, explosions or other mods' item pipes. Claims stay the real protection.
- Home Assistant may lock a lock whose chunk is not loaded: it locks when the chunk loads.
- It has no Raw Link.
- **Wires:** it reads `locked`, `lock`, `unlock` and `toggle`, and sends `locked` and `attempt`. A Wall Switch's `press` into `toggle` or a Redstone Input's `powered` into `unlock` opens it.

## Alarm Panel

A keypad on the wall that turns the security devices into one alarm system, and Home Assistant's alarm panel card in the world.

**The keypad**

A right-click opens the *Keypad* tab: the digits, *C* and erase, and the keys *Arm away*, *Arm home* and *Disarm*.

- A player who may configure the panel types a code of 4 to 8 digits and presses *Set code*. This works only while it is disarmed. *Remove* takes the code away.
- Without a code the panel does not arm.
- Players who may use it press *Arm away* or *Arm home*, without a code.
- To disarm, type the code and press *Disarm*.
- A new panel is *private*: only its owner and operators use it. Set its access mode to *claim* or *public* to let others arm and disarm with the code ([Access tab](Using-Devices#access-tab)). They do not see *Set code*.

**States**

| State | Light | What happens |
|---|---|---|
| `disarmed` | Green | Triggers do nothing. |
| `arming` | Amber, blinking | The *Exit delay* to leave the room; then armed. It beeps each second. |
| `armed_home` | Red | Only `trigger_home` triggers it. |
| `armed_away` | Red | `trigger_home` and `trigger_away` trigger it. |
| `pending` | Amber, blinking | The *Entry delay* to disarm; then triggered. The keypad shows "Entry delay". |
| `triggered` | Red, flashing | For the *Siren duration*; then armed again as before. |

**State**

- `state`: one of the states in the table
- `armed`: true while armed, pending, or triggered while armed
- `triggered`
- `time_left`: seconds left of the delay or the siren
- `trigger_source`: the kind of device that triggered it last, e.g. `Vibration Sensor`, or `Home Assistant`
- `wrong_codes`: the wrong codes since it was placed
- `lockout`: seconds left in which it takes no code
- `code_set`: whether it has a code; never the code
- `exit_delay`, `entry_delay` (0-600 s, default 30) and `siren_duration` (0-3600 s, default 180; 0 is until disarmed)
- `location`

**Commands**

- Home Assistant's alarm panel sends `{"action":"ARM_AWAY"}`, `ARM_HOME`, `DISARM` or `TRIGGER` on `…/set`, with `"code":"1234"` to disarm.
- `TRIGGER` (a panic) triggers it at once, from any state.
- The delays are settings: `/set/exit_delay`, `/set/entry_delay`, `/set/siren_duration`.
- Disarming needs the code everywhere but on a wire.

**Wires make the system**

| Into the panel | From | Effect |
|---|---|---|
| `trigger_home` | A Smart Lock's `attempt`, a door's Vibration Sensor | The perimeter: triggers it armed home and armed away |
| `trigger_away` | A Vibration Sensor, Presence Sensor or Redstone Input inside | Triggers it armed away only |
| `arm_away`, `arm_home`, `disarm` | A switch or a timer | Arms or disarms it, without a code |

| Out of the panel | Into | Effect |
|---|---|---|
| `triggered` | A Speaker's `state` | Sounds the siren |
| `state` | A Signal Beacon's `alarm` | Shows the alarm state across the map |
| `armed`, `state` | Lamps and outputs | Switch with the alarm |

- Only players who may configure the panel make wires to it, so a wire may arm and disarm it without a code. Whoever can press a switch wired to `disarm` disarms it.
- Set the Speaker's *Duration* at least as long as the *Siren duration*. A Speaker stops at the end of its own duration.

**Home Assistant**

- An alarm control panel, the main entity: disarmed, arming, armed home, armed away, pending or triggered. Its card asks for the code to disarm, and the panel checks it.
- An *Alarm* event: `arm` (with `mode` home or away), `disarm`, `trigger` (with the `zone` home, away or panic, and the `source`), `wrong_code`.
- *Triggered*, *Trigger source*, *Wrong codes* and *Time left*.
- The settings *Exit delay*, *Entry delay* and *Siren duration*.
- The diagnostics *Lockout* and *Code set*.

**The code**

- The panel keeps only a salted, slow hash of the code. The code is never in its state, Home Assistant's discovery, the device registry, a log line or the screen.
- Three wrong codes in a row, on the keypad or from Home Assistant, lock it out for 30 s. The next three lock it out for 60 s, doubling up to 15 minutes. A right code ends that.
- Each wrong code raises an anonymous `wrong_code` event.
- A panel broken and placed again has no code and is disarmed.
- Home Assistant sends the code over MQTT. Use TLS on the broker ([Broker Setup](Broker-Setup)).

**Behaviour**

- It beeps through the delays and sounds short notes when it arms, disarms and hears a wrong code.
- An unloaded panel watches nothing and takes no command. Keep its chunk and the chunks of its sensors loaded.
- It has no Raw Link.

## Signal Beacon

A lens you put on top of a vanilla beacon, or anywhere in its beam. It colours the beam on command, so a status shows across the map.

**State**

- `state`, `brightness`, `color_mode` and `color`: the light, as a Smart Lamp's
- `effect`: `off` or `blink` (once a second)
- `dye`: the dye colour the beam has
- `beacon`: `beam`, `inactive` (a beacon without its pyramid) or `no_beacon`
- `location`

**Commands**

- `{"state":"ON","color":{"r":255,"g":0,"b":0}}`, `OFF`, `TOGGLE`, as for a lamp.
- `{"color":"light_blue"}`: a dye name is that dye.
- `{"effect":"blink"}` blinks it; `off` ends it.
- `/set/alarm` with an alarm state (`disarmed`, `arming`, `armed_home`, `armed_away`, `pending`, `triggered`) shows it as a wired Alarm Panel would.
- A right-click switches it. Its screen has the switch and the colour picker.

**Behaviour**

- The beam takes one of the 16 dye colours, as stained glass gives it. A colour becomes the nearest dye: pure green is lime, pure blue is blue, a dimmed white is a grey.
- The state reports the colour the beam really has.
- Off, or between two blinks, it stops the beam like an opaque block, and the beacon's effects pause too.
- All Signal Beacons blink in step.
- Glass below it mixes with its colour, as vanilla mixes glass.
- Without a beacon below, it is a coloured lens and nothing more.
- Home Assistant may switch a beacon whose chunk is not loaded: it changes when the chunk loads.
- Signal Beacons can be [grouped](Wires-and-Groups#groups) as lamps can.
- **Wires:** an Alarm Panel's `state` into its `alarm` (the wire [Link mode](Configurator#link-mode) offers first between the two):

| Alarm state | Beam |
|---|---|
| `disarmed` | Lime |
| `arming`, `pending` | Orange, blinking |
| `armed_home`, `armed_away` | Red |
| `triggered` | Red, blinking |

A Smart Lamp's `light` wires to it too.

**Home Assistant**

- A light, the main entity, with an RGB colour and the effects *off* and *blink*. It has no brightness of its own: dimming moves to darker dyes.
- *Beam colour*: the dye.
- The diagnostic *Beacon*.
