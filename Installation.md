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