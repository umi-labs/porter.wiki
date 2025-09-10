Run:
```bash
porter init
```

Prompts (typical):
- Source System: wordpress | umbraco | custom
- WordPress Input Type: api | file (wxr export)
- WordPress API URL: https://example.com/wp-json/wp/v2
- WordPress API Auth (optional): none | bearer | basic | apikey
- Target System: payload
- Target Format: seed files
- Output Directory: ./seed

Collection alignment:
- Name your collection (suggested from endpoint)
- Pick the source endpoint from discovered endpoints
- Provide target collection config path (e.g., ./src/collections/pages.ts)

Example prompt flow:
```bash
Endpoint (1/5):
What would you like to name this collection
(suggested: pages): pages
Which endpoint does this match up to on your source?
(please use space to select, one selection only)
/pages (selected)
/posts
/locations
/hotels
/team-members
Which collection config does this match up to on your target?
./src/collections/pages
```