Common errors
- No configuration found
  - Run `porter init` and confirm `porter.config.toml` is at repo root
- Auth errors (401/403)
  - Check `wordpress_auth_type` and credential keys
- Pagination incomplete
  - Ensure API exposes `X-WP-TotalPages` or rerun; retries/backoff are enabled
- Interactive mapping not showing
  - `interactive = true` in config or pass `--interactive`

Validation issues
- Use `porter --dry-run` to validate mappings
- Confirm target collection schema path exists and is correct

Logs
- Use `--verbose` or `--debug` CLI flags for detailed output

Related:
- See [Generate & Porter Format](/umi-labs/porter/wiki/Generate-&-Porter-Format), [Sources: WordPress](/umi-labs/porter/wiki/Sources:-Wordpress), and [Targets: Payload](/umi-labs/porter/wiki/Targets:-Payload).