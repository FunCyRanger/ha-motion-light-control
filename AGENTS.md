# AGENTS.md

Repo contains one Home Assistant blueprint (`motion_light.yaml`) and its README. No build, tests, CI, or package structure.

## Key facts

- `motion_light.yaml` is a Home Assistant automation blueprint, not application code.
- `!input` tags are HA-specific. Plain Python/YAML parsers reject them. Strip `!input ` prefixes to validate structure.
- YAML indentation is critical — prior bugs broke import. `variables:` and `if:` under `sequence:` must be sibling list items; `timeout:` under `wait_for_trigger:` must be at mapping-key level.
- Inputs: `motion_sensors`, `light_entities` (accepts `light` and `switch` despite the name), `off_delay`, `enable_switch`, `dark_mode_switch`, `override_select` (required), `cycle_switch` (optional, empty selector), `auto_flag` (required internal state), `transition`.
- Manual override is required; cycle switch is optional.
- No tests/CI — verified by importing the blueprint into Home Assistant.
- Push changes to `master` on github.com/FunCyRanger/ha-motion-light-control. No release process.
