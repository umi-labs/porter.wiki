Modes
- API (recommended)
- File (WXR export) [planned]

API configuration
- `wordpress_input_type = "api"`
- `wordpress_api_url = "https://example.com/wp-json/wp/v2"`

Auth options
- `wordpress_auth_type = "bearer"` + `wordpress_bearer_token`
- `wordpress_auth_type = "basic"` + `wordpress_basic_username` + `wordpress_basic_password`
- `wordpress_auth_type = "apikey"` + `wordpress_api_key_header` + `wordpress_api_key`
- `wordpress_auth_type = "none"`

Endpoints supported
- posts, pages, media (MVP)
- more (users, categories, tags) planned

Resilience
- Uses `X-WP-TotalPages` for pagination when present
- Retries with exponential backoff (handles 429 and transient errors)
- Auth headers applied per auth type