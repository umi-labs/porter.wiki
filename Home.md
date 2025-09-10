Porter is a high-performance, Rust-based CLI for migrating content between systems. It’s designed for internal developer use and optimized for repeatable, reliable migrations.

Recommended reading order:
- [Quick Start](/Quick-Start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Init Flow](#init-flow)
- [Generate & Porter Format](#generate--porter-format)
- [Migrate](#migrate)
- [Sources: WordPress](#sources-wordpress)
- [Targets: Payload](#targets-payload)
- [Mapping (Interactive)](#mapping-interactive)
- [Development Guide](#development-guide)
- [Troubleshooting](#troubleshooting)

Key capabilities:
- Multi-source (WordPress API/WXR, Umbraco JSON)
- Multi-target (MVP: Payload seed files)
- Porter format normalization for consistent mapping
- Interactive mapping (default ON)
- WordPress API auth (bearer/basic/apikey), retries/backoff, and pagination handling