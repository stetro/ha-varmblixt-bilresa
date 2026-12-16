# IKEA VARMBLIXT + BILRESA

Home Assistant blueprint that recreates the standalone behavior of an IKEA
VARMBLIXT lamp paired with an IKEA BILRESA two-button Matter remote.

## Controls

| Action | Button 1 | Button 2 |
|---|---|---|
| Single press | Turn on | Turn off |
| Double press | Next colour preset | Previous colour preset |
| Hold | Increase brightness | Decrease brightness |

Colour cycling uses the 12 presets from
[s4umon/ikea-varmblixt-donut-presets](https://github.com/s4umon/ikea-varmblixt-donut-presets/blob/main/presets.json)
and needs no helper entities.

## Import

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fstetro%2Fikea-varmblixt-bilresa%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fikea%2Fikea_varmblixt_bilresa.yaml)

After importing, create a new automation from the blueprint and select:

- **Lamp:** your VARMBLIXT light entity (or any colour-capable light)
- **Button 1 event entity:** the Matter event entity for Taste 1
- **Button 2 event entity:** the Matter event entity for Taste 2

Optional settings:

- **Brightness step:** default `25` on the 0–255 brightness scale
- **Dimming interval:** default `200 ms`

Button event entities are typically named `event.<device>_button_1` and
`event.<device>_button_2`.

## Manual installation

Copy `blueprints/automation/ikea/ikea_varmblixt_bilresa.yaml` to
`/config/blueprints/automation/ikea/` and restart Home Assistant. No restart is
required for a newly added blueprint; a restart is needed when replacing an
existing file because Home Assistant caches loaded blueprints.