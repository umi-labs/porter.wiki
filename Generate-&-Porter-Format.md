Run:
```bash
porter generate
```

What happens:
- Reads `porter.config.toml`
- For each collection:
  - Fetches source data
  - Normalises into porter-format JSON in `./porter-format/<collection>.json`
  - Starts interactive mapping (default ON), or auto-maps if `interactive=false`
  - Writes mappings to `./mappings/<collection>.<source>-to-<target>.json`

Porter Format (summary)
- Consistent shape across sources
- Example fields: `id`, `type`, `slug`, `title`, `content`, `excerpt`, `status`, `created_at`, `updated_at`, `author`, `categories`, `tags`, `featured_media`, `media`, `meta`, `acf`
- Dates normalised to ISO8601
- Coordinates as GeoJSON Point when combined
- One JSON file per collection with an array of documents

See also: `docs/porter-format.md` in the repository
