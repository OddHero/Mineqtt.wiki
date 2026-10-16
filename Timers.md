MineQTT has four timer blocks. Each is a device: it pulses its redstone output on a schedule, reports its fires to MQTT and Home Assistant (at most 4 a second), and passes every fire to other devices through [wires](Wires-and-Groups#wires) without the broker. A Daylight Timer wired to your lamps switches them at sunset with no automation at all.

## The four timers

| Timer | Fires | Pulse length |
|---|---|---|
| Interval Timer | Every `interval` `unit` | 1 tick |
| Daylight Timer (formerly Game Time Timer) | Once a game day at `trigger_at` | 30 ticks |
| Alarm Clock | Once a game day at its `time` | 30 ticks |
| Cron Timer | By a cron expression on the server's clock; see [Cron Timer](#cron-timer) | 1 tick |

Timers are devices, so they count against `limits.maxDevicesPerPlayer` ([Limits](Configuration#limits)). The four timers cycle into each other in the crafting grid ([Timer cycle](Crafting#timer-cycle)).

## State and settings

Every timer has:

- `enabled`
- `next_fire` (see [Next fire](#next-fire))

Plus the schedule of its kind:

| Timer | Schedule fields |
|---|---|
| Interval Timer | `interval` (1-1 000 000) with `unit` (`ticks`, `seconds`, `minutes`, `hours`) |
| Daylight Timer | `trigger_at` (`sunrise`, `noon`, `sunset`, `midnight`, `custom`) with `time` (HH:MM, for `custom`) |
| Alarm Clock | `time` |
| Cron Timer | `cron` (up to 64 characters, empty for no schedule) |

## Firing

- Each fire pulses the block's redstone output: 1 tick for the Interval and Cron Timer, 30 ticks for the Daylight Timer and the Alarm Clock.
- Each fire publishes `{"event_type":"fired","source":"schedule"}` on `…/action`, at most 4 a second. Wires get every fire.
- A new interval or unit restarts the count.
- As in v1, the tick that ends a pulse is not counted. A 20-tick interval therefore fires every 21 ticks.
- The Daylight Timer and the Alarm Clock fire once a game day at their time. A `/time set` back over that time does not fire them again that day.

## Commands

- `{"state":"OFF"}` or `/set/enabled` `false` disarms the schedule.
- Enabling never fires at once.
- `{"trigger":"PRESS"}` fires at once with `source` `manual`, also while the timer is disabled. The same action is Home Assistant's *Trigger now*, the *Controls* tab's button and `/mineqtt devices action <timer> trigger`.
- During the pulse of the last fire, a trigger is refused with the reason.

## Cron Timer

The Cron Timer follows the server's clock in the server's time zone. Its expression has seven fields, in this order:

1. tick (0-19)
2. second
3. minute
4. hour
5. day of month
6. month
7. weekday

Examples:

- `0 */5 * * * * *` fires every 5 seconds.
- `0 0 30 7 * * 1-5` fires at 07:30 on weekdays.

A step takes every n-th value:

- `*/n` from the field's first value
- `v/n` from `v` to the field's last value
- `a-b/n` within the range

Its *Schedule* tab edits the expression field by field, with presets and the next three fires.

## Next fire

`next_fire` is an ISO-8601 time with the server's offset (`Z` on a UTC server). For the tick-driven kinds it is an estimate from the tick rate.

`next_fire` is empty:

- when the next fire is under 60 s ahead
- while the timer is disabled
- while the game is frozen (`/tick freeze`), for every timer but the Cron Timer
- for the Daylight Timer and the Alarm Clock while the day clock stands (`gamerule advance_time false`, `/time pause`). A clock slowed by `/time rate` keeps running, and their estimate follows its rate.
- when no fire comes within 400 days

It comes back within a tick or two once the clock or the ticks run again.

It changes only when it moves by more than 5 s. It is worked out again on every fire, on every edit and every 60 s.

The *Controls* tab's status line says what comes next, e.g. "Next 06:00, in 19 min".

## Raw Link

A timer's [Raw Link](Raw-Links) publishes `ON` on each fire, never retained, at most 4 a second.

## Unloaded timers

- Timers keep running while the broker is down.
- Unloaded, they do not tick. They are unavailable then and refuse commands.
