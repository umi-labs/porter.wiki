1) Install
```bash
brew install umi-labs/tap/porter
porter --version
```

2) Init in target repo
```bash
porter init
```
- Select source and format (e.g., WordPress → api, or file (wxr))
- Select target (Payload) and target format (seed files)
- Provide required details (e.g., WordPress API URL, optional auth)
- Align collections (endpoint discovery and target collection config path)

3) Generate
```bash
porter generate
```
- Fetches source data per collection
- Writes normalised porter-format JSON
- Starts interactive mapping (default ON)
- Persists mapping files

4) Migrate (MVP: Payload seed files)
```bash
porter migrate
```
- Reads porter-format + mappings
- Emits Payload seed files to configured output dir


## Installation
- Message: Add install methods and verification

Recommended: Homebrew
```bash
brew install umi-labs/tap/porter
brew upgrade porter
porter --version
```

Pre-built binaries
- See [GitHub Releases](https://github.com/umi-labs/porter/releases)

Build from source
```bash
git clone https://github.com/umi-labs/porter.git
cd porter
cargo build --release
cargo install --path .
```