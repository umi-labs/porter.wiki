Porter uses a root-level `porter.config.toml`.

Global
```toml
source = "wordpress"            # or "umbraco"
target = "payload"
output = "./seed"
interactive = true
verbose = true
dry_run = false
```

WordPress API metadata
```toml
[metadata]
wordpress_input_type = "api"
wordpress_api_url = "https://example.com/wp-json/wp/v2"

# Optional auth
wordpress_auth_type = "bearer" # or "basic" | "apikey" | "none"
wordpress_bearer_token = "<token>"
# or
wordpress_basic_username = "user"
wordpress_basic_password = "pass"
# or
wordpress_api_key_header = "X-API-Key"
wordpress_api_key = "<key>"
```

Collections
```toml
[[collections]]
name = "pages"
source_data = "pages"  # WordPress endpoint, or file path for file sources
collection_path = "./src/collections/pages.ts"
locale = "en"
```