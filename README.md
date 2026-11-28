# Motion Sensor Light Control

A reusable Home Assistant **blueprint** that turns lights on when motion is detected, keeps them on for a configurable delay after all motion sensors are clear, and then turns them off — unless you turned the lights on yourself.

It also includes a **manual override** (Auto / On / Off) so you can force the lights with a single hardware switch or dashboard toggle.

## What it does

| Situation | Result |
|-----------|--------|
| Any motion sensor detects motion | All lights turn on (if off) |
| One sensor clears, others still active | Lights stay on |
| All sensors clear, delay elapses | All lights turn off (only if automation turned them on) |
| Light turned on manually before detection | Automation leaves it alone |
| Override set to **On** | Lights forced on, automation paused |
| Override set to **Off** | Lights forced off, automation paused |
| Override set to **Auto** | Normal motion automation resumes |
| Master enable switch off | Automation does nothing |
| Only-when-dark switch on, but it's daytime | Lights will not turn on |

## Files

- `blueprints/automation/person_detection_light_control.yaml` — the blueprint
- `automations/cycle_override_switch.yaml` — example automation to cycle the override with a hardware switch
- This `README.md` — installation and usage guide

## Installation

### 1. Create helpers

Go to **Settings → Devices & Services → Helpers → Create Helper** and create these:

| Helper | Type | Example entity ID | Purpose |
|--------|------|-------------------|---------|
| Master Enable | Toggle | `input_boolean.master_enable` | Turn this off to disable the automation entirely |
| Only When Dark | Toggle | `input_boolean.only_when_dark` | Turn on to restrict activation to sunset → sunrise |
| Automation State | Toggle | `input_boolean.auto_state` | Internal memory used by the automation (do not touch manually) |
| Manual Override | Dropdown list | `input_select.motion_override` | Options: `Auto`, `On`, `Off` |

> For the **Manual Override** dropdown, add exactly three options: `Auto`, `On`, `Off`. You can add this helper to your dashboard for quick manual control.

### 2. Add the blueprint

Copy the file into your Home Assistant config folder:

```
config/blueprints/automation/person_detection_light_control.yaml
```

Then go to **Settings → Automations & Scenes → Blueprints** and click **Reload blueprints** (or restart Home Assistant).

### 3. Create an automation from the blueprint

1. Go to **Settings → Automations & Scenes → Automations → Create Automation**
2. Select **Motion Sensor Light Control**
3. Configure the inputs:

| Input | What to select |
|-------|----------------|
| Motion sensors | One or more binary sensors (e.g. `binary_sensor.cam1_person_detection`, `binary_sensor.garden_motion`) |
| Lights or switches to control | One or more lights/switches (e.g. `switch.nali_nachtlicht`, `light.hallway`) |
| Delay after all clear | Seconds to stay on after all sensors are clear (slider: 1–10 minutes) |
| Master enable switch | `input_boolean.master_enable` |
| Only-when-dark switch | `input_boolean.only_when_dark` |
| Manual override | `input_select.motion_override` |
| Automation state helper | `input_boolean.auto_state` |
| Transition | Fade time in seconds (default: `1`) |

4. Save and enable the automation.

### 4. Cycle the override with a hardware switch (optional)

If you have a wall switch or button you want to use to cycle through **Auto → On → Off → Auto**, use the example automation in `automations/cycle_override_switch.yaml`.

Adjust the trigger entity to match your switch. Each press calls `input_select.select_next`, which moves the dropdown to the next option.

## How it works under the hood

- **Detection:** Every motion sensor has a `motion.detected` trigger. If any sensor sees motion, the lights turn on.
- **All-clear delay:** Every motion sensor has a `motion.cleared` trigger. When the last sensor goes clear, the automation waits the configured delay. If motion is detected again during that wait, the timer is cancelled and the lights stay on.
- **Manual respect:** The automation only turns lights off if it was the one that turned them on (tracked by the `auto_flag` helper). If you switched a light on manually, the flag stays off and the light is never turned off by this automation.
- **Override:** The `input_select` lets you force the lights on or off. Switching back to `Auto` immediately evaluates the current motion state and resumes normal operation.

## Requirements

- Home Assistant with blueprint support
- At least one binary sensor for motion/person detection
- Four helpers (see step 1)

## License

Use freely. No warranty.