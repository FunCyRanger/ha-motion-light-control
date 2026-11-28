# Motion Light Blueprint

Turns lights on when motion is detected, off after all sensors are clear for a set delay. Lights you switched on manually are never turned off by this automation.

## Setup

1. **Create 4 helpers** (Settings → Devices & Services → Helpers):
   - 3 × Toggle: `master_enable`, `only_when_dark`, `auto_state`
   - 1 × Dropdown list: `motion_override` with options `Auto`, `On`, `Off`

2. **Add blueprint**: copy `motion_light.yaml` to `config/blueprints/`, reload blueprints in Home Assistant.

3. **Create automation** from the blueprint and select your entities.

## Behavior

| Override | Lights |
|----------|--------|
| Any motion | All lights turn on (if off) |
| All clear + delay | Lights turn off (only if automation turned them on) |
| Override = On | Lights forced on |
| Override = Off | Lights forced off |
| Override = Auto | Lamp blinks once, then normal motion control resumes |

## Optional

- **Cycle Switch**: assign a hardware switch/button to cycle Auto → On → Off → Auto with one press.
- **Only-when-dark**: enable to restrict activation to sunset → sunrise.
