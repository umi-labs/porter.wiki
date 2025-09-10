Run:
```bash
porter migrate
```

What happens:
- Reads `./porter-format/<collection>.json`
- Loads mapping (non-interactive)
- Transforms documents
- Emits Payload seed files to `<output>/<collection>/<collection>.seed.ts`

Outputs:
- Seed files per collection
- Summary per collection:
  - Documents processed
  - Output path

Notes:
- Ensure `porter generate` ran successfully first (porter-format and mappings must exist).