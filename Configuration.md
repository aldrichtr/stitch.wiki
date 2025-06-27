# Configuration

## Locations

There are three locations that stitch looks for configuration items:

- System: $env:ProgramData/stitch
- User: $env:APPDATA/stitch
- Project: .stitch

These are "hard coded" in `Configuration.psd1` in the module directory.

stitch will look for configuration items in each of these locations in order,
and if found it will merge the settings there into the $BuildInfo table.

## Configuration files

configuration files can be stored in `psd1`, `yaml`, `json`, or `toml`.  This
does introduce a dependency on modules for converting yaml and toml.
