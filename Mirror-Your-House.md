The Home Assistant twin brings real Home Assistant entities into Minecraft and lets Minecraft switch them back. It arrived with milestone 3 (0.7.0). This page explains what it does and how to set up Home Assistant for it.

## What it does

Some examples:

- A Smart Lamp lights up with the real kitchen light.
- A Redstone Output opens a piston door with the real front door.
- A Display Panel shows the outdoor temperature.
- A pressure plate in the game switches the real hallway light.

Who decides what:

- **Home Assistant** decides what Minecraft may see (a label and the statestream include) and what it may switch (a second label and a blueprint).
- **The server** decides who may bind blocks.
- **Loop protection** makes sure a mirrored block never echoes Home Assistant's own changes back.

Once Home Assistant is set up, continue with:

- [Binding Blocks](Binding-Blocks): make a block follow an entity.
- [Control from Minecraft](Control-from-Minecraft): switch the real entity from the game, and use blocks as triggers.
- [MQTT Device Presets](MQTT-Device-Presets): mirror an MQTT device without Home Assistant.
- [Twin Troubleshooting](Twin-Troubleshooting): what the health line means.

## Set up Home Assistant

The setup takes about five minutes. You need Home Assistant 2025.2 or newer with its MQTT integration on the same broker as MineQTT.

### 1. Publish the entities' states with `mqtt_statestream`

Add this to `configuration.yaml` and restart Home Assistant. Statestream is configured in YAML only. It starts only after a restart that follows the MQTT integration's setup.

```yaml
mqtt_statestream:
  base_topic: ha_statestream     # MineQTT's twin.statestreamBase; never "homeassistant", never under mineqtt/
  publish_attributes: true       # colour, brightness, unit, min/max and options are attributes
  publish_timestamps: true       # last_updated tells a fresh value from an old retained one
  include:
    entities:
      - light.kitchen_ceiling
      - binary_sensor.front_door
      - sensor.outdoor_temperature
      - scene.movie_night
```

- **Keep the `include:` list tight.** Statestream publishes about 8 retained topics per entity (26 for a climate entity) and keeps them on the broker for good.
- Including whole domains (`include: domains: [light, switch]`) is fine for a small installation.
- Whatever you include, MineQTT never reads `person`, `device_tracker`, `zone`, `camera` or `alarm_control_panel` entities. They carry locations, occupancy and alarm codes.

`base_topic` must match MineQTT's [`twin.statestreamBase`](Configuration#home-assistant-twin).

### 2. Create two labels

1. Open Settings → Areas, labels & zones → Labels.
2. Create *MineQTT read* and *MineQTT control*.

Home Assistant gives them the ids `mineqtt_read` and `mineqtt_control`, which the blueprints expect. If you choose other names, set the blueprints' label inputs.

### 3. Import both blueprints

Import both blueprints and create an automation from each. The defaults fit steps 1 and 2.

#### MineQTT catalog

[![Import the MineQTT catalog blueprint.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FOddHero%2FMineqtt%2Fblob%2Fmain%2Fdocs%2Fblueprints%2Fautomation%2Fmineqtt%2Fmineqtt_catalog.yaml)

File: [`mineqtt_catalog.yaml`](https://github.com/OddHero/Mineqtt/blob/main/docs/blueprints/automation/mineqtt/mineqtt_catalog.yaml)

It publishes the labelled entities under `ha_statestream/_mineqtt/`: retained, one list per domain, with a fresh snapshot of each. It publishes:

- at Home Assistant's start;
- when labels, entities or devices change;
- every 10 minutes;
- whenever a MineQTT server asks: 5 s after it connects, after each Home Assistant start, and on `/mineqtt twin refresh`.

#### MineQTT control

[![Import the MineQTT control blueprint.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FOddHero%2FMineqtt%2Fblob%2Fmain%2Fdocs%2Fblueprints%2Fautomation%2Fmineqtt%2Fmineqtt_control.yaml)

File: [`mineqtt_control.yaml`](https://github.com/OddHero/Mineqtt/blob/main/docs/blueprints/automation/mineqtt/mineqtt_control.yaml)

It carries out Minecraft's requests, within strict limits:

- only for entities, or entities of devices, labelled *MineQTT control*;
- only the domains you allow (locks and climate devices are off unless you add them);
- only fixed actions and data keys: never a lock's `open`, a code, `flash` or a script's variables;
- one entity per request.

What else it does:

- It answers every request on `…/ha_response`, before it calls the action, so even a failing call is answered.
- It writes accepted requests to the logbook: "Minecraft: turn on by Steve via Porch Lamp". When no player caused the request, it says "by a redstone signal". The *Log accepted requests* input turns this off.
- Its *Request topic* input serves every MineQTT server on the broker by default. Enter `mineqtt/<bridgeId>/bridge/ha_request` to serve one server only.

> **Note:** The badges open your own Home Assistant's import dialog, through my.home-assistant.io. They need the files on the repository's `main` branch, which they are from the 0.7.0 release on. You can also paste the file links into Settings → Automations & scenes → Blueprints → Import blueprint.

### 4. Label what Minecraft may see and switch

- Put *MineQTT read* on entities (or whole devices) the game may show.
- Put *MineQTT control* on those it may also switch. Control implies read.
- A label change reaches the game within about 3 s. Removing a label takes the entity out of Minecraft's reach at once.

A labelled entity also needs to be in the statestream `include:` to change live in the game. This template (Developer Tools → Template) prints the labelled entities, those of labelled devices included, as a list to paste after `entities:`:

```jinja
{%- set ns = namespace(ids=[]) -%}
{%- for label in ['mineqtt_read', 'mineqtt_control'] -%}
  {%- set ns.ids = ns.ids + (label_entities(label) | list) -%}
  {%- for dev in label_devices(label) -%}{%- set ns.ids = ns.ids + (device_entities(dev) | list) -%}{%- endfor -%}
{%- endfor -%}
{{ ns.ids | unique | sort | list }}
```

Without devices, `{{ label_entities('mineqtt_read') | list }}` is enough.

### 5. Check it from the game

1. On a dedicated server the twin starts off. Set [`twin.allowedEntities`](Configuration#home-assistant-twin), for example `["light.*", "binary_sensor.front_door", "sensor.outdoor_*"]`, or `["*"]` when every labelled entity may be bound.
2. Restart the server. NeoForge also reloads `mineqtt.toml` while it runs.
3. Run `/mineqtt twin status`. It says how many entities the catalog shares and when it was generated.
4. Run `/mineqtt twin entities`. It lists what you may bind.
5. Run `/mineqtt twin ping`. It answers "pong" when the control blueprint runs.

On a broker that other clients share, also restrict the twin's topics: see [Home Assistant twin topics](Broker-Setup#home-assistant-twin-topics).

## Without the catalog blueprint

The twin also works without the catalog blueprint, with these differences:

| | Without the catalog blueprint | With it |
|---|---|---|
| What MineQTT lists | What statestream publishes (after 10 s) | The labelled entities |
| What can be bound | Every entity `twin.allowedEntities` lets through | Only labelled entities |
| Stale values | A value left stale on the broker by a Home Assistant restart stays until the entity changes | The catalog's fresh snapshot replaces it |
| Label removed | — | A bound entity whose label goes away shows *Not shared* |

## Privacy

- **Everyone nearby sees a mirrored block.** What it shows reaches every player near it: the lamp's colour, the output's level, the panel's text. That is the feature, so mirror only what the players of your server may see.
- **Entity ids stay on the server.** The entity's id and name never go to players' games with the block.
  - Only players who may configure a block see which entity it follows or switches: on the Home Assistant tab, its status line and its links list.
  - Everyone else reads that it mirrors a Home Assistant entity or an MQTT device.
  - The entity picker answers only players who may bind, with allowed, shared entities only.
- **The broker sees the binding.** A bound block's state topic on the broker names the entity (`binding.entity`, for the *Binding* entity in Home Assistant). Any broker client can read it, and so can players who may configure the block, in the explorer.
- **Requests name the player.** Requests carry the player's name (`origin.player`), which Home Assistant writes to its logbook. Turn the logbook line off in the control blueprint if you do not want that.
- **The world stores little.** The world saves only a block's own state and its binding, never Home Assistant's entity data or the catalog.
- **The catalog is filtered.** It lists only whitelisted attributes, never locations, codes, tokens or pictures.
