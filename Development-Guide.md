Architecture
- CLI-first
- Plugin adapters for sources/targets
- Porter format normalisation → Interactive mapping → Target emission

Policies
- DRY: remove duplication and unused code
- ≥ 75% combined unit + integration test coverage
- Error handling with `anyhow`/`thiserror`
- Async with `tokio`; retries/backoff; structured concurrency

Testing
```bash
cargo test
```
- Add integration tests for end-to-end flows (WP API → porter-format → mapping → seed)