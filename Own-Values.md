# Own Values

Values from your own calibration or a manufacturer's data sheet go into TOML files in the `manual/` folder of the
repo. They have the **highest priority** and override every source.

```toml
# manual/geeetech-pla.toml
brand = "Geeetech"
material = "PLA"
name = "PLA"
# diameter = 1.75

[values]
nozzle_temperature = 205
nozzle_temperature_initial_layer = 210
filament_flow_ratio = 0.98
filament_max_volumetric_speed = 18
fan_min_speed = 100
```

- `brand`, `material` and `name` are required. They are matched like any other source (see
  [[How Profiles Are Built]]): spelling does not matter, "PLA+" equals "PLA Plus". If nothing matches, a new
  profile is created.
- Then run `python3 bfp.py update`, or `python3 bfp.py build` to rebuild offline from the fetched sources.
- The `manual/` folder is only read when the tool runs from the cloned repo.

## Allowed keys

The Bambu Studio names:

| Group | Keys |
|---|---|
| Nozzle | `nozzle_temperature`, `nozzle_temperature_initial_layer`, `nozzle_temperature_range_low`, `nozzle_temperature_range_high` |
| Plates | `hot_plate_temp`, `textured_plate_temp`, `cool_plate_temp`, `eng_plate_temp`, `supertack_plate_temp`, each also with `_initial_layer` |
| Cooling | `fan_min_speed`, `fan_max_speed`, `overhang_fan_speed`, `additional_cooling_fan_speed`, `close_fan_the_first_x_layers`, `fan_cooling_layer_time`, `slow_down_layer_time`, `slow_down_min_speed` |
| Flow and retraction | `filament_max_volumetric_speed`, `filament_flow_ratio`, `filament_retraction_length`, `filament_retraction_speed` |
| Material | `filament_density`, `temperature_vitrification` |

And four helper keys that are not written to the profile directly:

| Key | Meaning |
|---|---|
| `_bed` | bed temperature for Textured PEI and Smooth PEI / High Temp |
| `_bed_first` | the same for the first layer |
| `_bed_min`, `_bed_max` | the manufacturer's bed range, used for checks and derived values |

An unknown key, a missing field or a value that is not a number stops the build with an error naming the file.
Your values pass the same P1S checks as all others.
