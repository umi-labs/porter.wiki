Interactive mapping (default ON)
- Runs after porter-format is generated
- For each target field:
  - Suggests likely source fields
  - Supports nested paths (dot notation), arrays (indexes and wildcards)
  - Allows transforms and fallback values
  - Shows progress for fields and collections

Core transforms
- combine_coordinates (lat_field, lng_field → GeoJSON Point)
- to_point (object with lat/lng → GeoJSON Point)
- split_comma (string → array)

Persistence
- Saved to `./mappings/<collection>.<source>-to-<target>.json`
- Can be edited manually if needed