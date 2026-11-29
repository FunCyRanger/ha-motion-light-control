# Motion Light Blueprint

Turns lights or switches on when motion is detected, off after all sensors are clear for a set delay. Entities you switched on manually are never turned off by this automation.

## Setup

1. **Create 4 helpers** (Settings → Devices & Services → Helpers):
   - 3 × Toggle: `master_enable`, `only_at_night`, `auto_state`
   - 1 × Dropdown list: `motion_override` with options `Auto`, `On`, `Off`

2. **Add blueprint**: copy `motion_light.yaml` to `config/blueprints/`, reload blueprints in Home Assistant.

3. **Create automation** from the blueprint and select your entities.

## Behavior

| Override | Entities |
|----------|----------|
| Any motion | All turn on (if off) |
| All clear + delay | Turn off (only if automation turned them on) |
| Override = On | Forced on |
| Override = Off | Forced off |
| Override = Auto | Blinks once, then normal motion control resumes |

## Optional

- **Cycle Switch**: assign a hardware switch/button to cycle Auto → On → Off → Auto with one press. Do NOT select a controlled light/switch as cycle switch.
- **Only At Night**: when ON, lights only turn on between sunset and sunrise. When OFF, lights turn on at any time.
