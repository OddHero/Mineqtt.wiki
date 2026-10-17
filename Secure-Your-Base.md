This guide builds an alarm system for your base from the [security devices](Security-Devices): Vibration Sensors at the door and inside, Smart Locks on the door and a chest, an Alarm Panel, a Speaker as the siren and a Signal Beacon that shows the alarm across the map. Home Assistant then arms and disarms it with its alarm panel card.

## What you need

- An Alarm Panel, two Vibration Sensors, two Smart Locks, a Speaker and a Signal Beacon. The recipes are on [Crafting](Crafting#recipes).
- A vanilla beacon on at least one pyramid layer, under the open sky, for the Signal Beacon.
- Name tags for the device names, and the [Configurator](Configurator) for the wires.
- For Home Assistant: MineQTT connected to the broker, and Home Assistant on the same broker ([Getting Started](Getting-Started)).

The system works on the server alone, without the broker. Home Assistant adds the card, the history and the automations.

## 1. Name the devices

Give each device its name with a name tag before Home Assistant first sees it. The wires and the Home Assistant entities then have the names this guide uses:

| Device | Name | Slug |
|---|---|---|
| Alarm Panel | Base Alarm | `base_alarm` |
| Vibration Sensor at the door | Door Sensor | `door_sensor` |
| Vibration Sensor inside | Hall Sensor | `hall_sensor` |
| Smart Lock on the door | Front Door Lock | `front_door_lock` |
| Smart Lock on the chest | Chest Lock | `chest_lock` |
| Speaker | Base Speaker | `base_speaker` |
| Signal Beacon | Base Beacon | `base_beacon` |

## 2. Lock the door and the chest

1. Right-click the front door with a Smart Lock. The plate sits on the door's side, and a double door locks as a pair.
2. Right-click the chest with the other Smart Lock. A double chest locks as a pair too.
3. A new lock is locked and *private*: only you and operators open it. Right-click the plate to unlock it; its light turns green.
4. Optional: set *Auto-relock* on the door's lock (its *Controls* tab), e.g. 10 seconds, so the door locks again behind you.

Hoppers pull nothing out of a locked chest. A hopper above it may still fill it.

## 3. Place the Vibration Sensors

1. Put the Door Sensor inside, next to the door. The alarm will listen only to its `door` vibrations.
2. Put the Hall Sensor in the middle of the base. On its *Controls* tab set *Detect* to `players`, so mobs and redstone contraptions stay quiet. Lower its *Range* if it hears the street outside.
3. Wool between a sensor and a vibration blocks it. Keep wool off the line from a sensor to what it should hear.

## 4. Place the Alarm Panel and set a code

1. Place the Alarm Panel on a wall inside, next to the door.
2. Right-click it. The *Keypad* tab opens.
3. Type a code of 4 to 8 digits and press *Set code*. Without a code the panel does not arm.
4. On its *Controls* tab, check the delays:
   - *Exit delay* (30 s): the time to leave after you arm it.
   - *Entry delay* (30 s): the time to disarm after you come in.
   - *Siren duration* (180 s): how long it stays triggered. 0 means until disarmed.

## 5. Place the Speaker and the Signal Beacon

1. Place the Speaker where it is heard, e.g. under the roof.
2. On its *Controls* tab, set *Tone* to `alarm`. Its default tone is `chime`.
3. Set its *Duration* at least as long as the panel's *Siren duration*, e.g. 180 s (600 s at most). A Speaker stops at the end of its own duration.
4. Place the Signal Beacon on top of the beacon. When the beam reaches it, its `beacon` state is `beam` (Home Assistant's *Beacon* diagnostic).

## 6. Wire the system

Make the wires with the Configurator's [Link mode](Configurator#link-mode): click the device that drives, then the device it drives, and pick the ports. Operators can also type them ([Group and wire commands](Commands#group-and-wire-commands)):

```
/mineqtt wires add front_door_lock.attempt base_alarm.trigger_home
/mineqtt wires add chest_lock.attempt base_alarm.trigger_home
/mineqtt wires add door_sensor.door base_alarm.trigger_home
/mineqtt wires add hall_sensor.vibration base_alarm.trigger_away
/mineqtt wires add base_alarm.triggered base_speaker.state
/mineqtt wires add base_alarm.state base_beacon.alarm
```

What each wire does:

- **The perimeter** (`trigger_home`): somebody without access at the door, or the door opening. It triggers the panel in both armed modes.
- **The chest** (`trigger_home` too): a refused hand at the chest is an intruder in either mode, so it goes with the perimeter, not with the inside.
- **The inside** (`trigger_away`): the Hall Sensor hearing a player. It triggers the panel only armed away, so you can move around at home.
- **The siren:** `triggered` sounds the Speaker and stops it when the panel is disarmed.
- **The beacon:** lime disarmed, orange blinking while arming and pending, red armed, red blinking when triggered. Link mode offers this wire first between the two.

## 7. Arm and test it

1. Press *Arm away* on the keypad. The panel blinks amber and beeps for the exit delay.
2. Leave and close the door. The panel turns red, and so does the beam.
3. Let a friend without access try the door. They get "is locked", and the panel starts the entry delay.
4. After the entry delay the panel flashes red, the Speaker sounds the alarm and the beam blinks red.
5. Type the code and press *Disarm*. The siren stops and the beam turns lime.

When you come home to an armed base, opening the door starts the entry delay: disarm it on the keypad before it ends.

*Arm home* is for when you are inside: the door and the chest still trigger it, the Hall Sensor does not.

## 8. Let others in

- Your housemates need access to the locks and the panel. Set the access mode of each to *claim* (the players your land claim trusts) or *public* ([Access tab](Using-Devices#access-tab)).
- Players with access open the door and the chest, and arm and disarm with the code. They do not see *Set code*.
- Operators pass every lock, unless the server turns off `smartLock.opsBypass` ([Configuration](Configuration#speaker-and-smart-lock)).

## 9. Add it to Home Assistant

1. On a dedicated server, expose the devices first: `/mineqtt devices expose base_alarm on`, and the same for the others ([Exposing a device](Home-Assistant#exposing-a-device)). Single player and LAN worlds show every device.
2. Add an alarm panel card for `alarm_control_panel.base_alarm`. It arms home and away without a code and asks for the code to disarm.
3. Or use the example dashboard [`docs/dashboards/mineqtt-security.yaml`](https://github.com/OddHero/Mineqtt/blob/main/docs/dashboards/mineqtt-security.yaml). It shows the alarm panel card, the locks, the vibrations and every device's events, the siren and the beacon. Paste it into a new dashboard's raw configuration editor, as for the [world dashboard](World-Telemetry#example-dashboard).

Entity ids follow the device names: `lock.front_door_lock`, `binary_sensor.hall_sensor`, `siren.base_speaker`. Home Assistant 2026.10 puts the area first for a device inside a [room](Rooms): in a room *Base* the Speaker becomes `siren.base_base_speaker`.

**An automation** that reaches the real house when the alarm goes off. Replace the phone and the light with yours:

```yaml
alias: Minecraft base alarm
triggers:
  - trigger: state
    entity_id: alarm_control_panel.base_alarm
    to: triggered
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: Minecraft
      message: "Base alarm: {{ states('sensor.base_alarm_trigger_source') }} triggered it."
  - action: light.turn_on
    target:
      entity_id: light.hallway
    data:
      flash: long
mode: single
```

- Without the wires of step 6, the same automation can sound the Speaker (`siren.turn_on` with `tone: alarm`) and colour the beacon (`light.turn_on` with `rgb_color: [255, 0, 0]` and `effect: blink`).
- Each Vibration Sensor also has device triggers per kind, e.g. "vibration door", for automations of their own.
- A Speaker can also tell the players nearby what happens, through its *Announcement*, once the server sets `speaker.allowAnnouncements` ([Announcements](Security-Devices#announcements)).

## Security notes

- **The code** is kept only as a salted, slow hash in the panel: never in its state, Home Assistant's discovery, a log line or the screen. Three wrong codes in a row lock the panel out for 30 s, then longer.
- **Use TLS on the broker.** Home Assistant sends the code to the panel over MQTT, in plain text without TLS ([Broker URI forms](Configuration#broker-uri-forms)).
- **Keep the broker private.** Whoever may publish to a lock's `…/set` topic unlocks it, and whoever may publish to the panel's arms it. Use a private broker with an ACL ([Broker Setup](Broker-Setup)).
- **Wires need no code.** Whoever can press a switch wired to the panel's `disarm` or a lock's `unlock` disarms or unlocks it. Hide such a switch, or lock it away.
- **Hoppers and pipes:** hoppers and hopper minecarts pull nothing out of a locked container. Other mods' item pipes still do.
- **Claims are the real protection.** A Smart Lock stops hands and hoppers, not pistons or explosions. A piston may push a trapdoor away, and the lock pops with it. Protect the base with a claim mod such as Flan.
- **Loaded chunks:** the panel and the sensors watch only while their chunks are loaded. A player near the base loads them, so an intruder is heard. From far away, Home Assistant shows the panel unavailable and cannot arm it, so arm it before you leave.
- **Privacy:** the sensors, the locks and the panel never tell who. A vibration's source is `player`, an attempt says how and on what, and *Trigger source* names a kind of device ([What devices tell about players](Privacy-and-Presence#what-devices-tell-about-players)).
