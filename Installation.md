# Installation

## npm / yarn / pnpm / bun

Requires Node.js >= 22.

```bash
npm install -g bsky-cli
yarn global add bsky-cli
pnpm add -g bsky-cli
bun add -g bsky-cli
```

## Homebrew (macOS / Linux)

```bash
brew install harveyrandall/tools/bsky-cli
```

## Standalone binary

Download from [GitHub Releases](https://github.com/harveyrandall/bsky-cli/releases).

Binaries are available for:
- macOS (arm64, x64)
- Linux (arm64, x64)
- Windows (x64)

## curl installer

```bash
curl -fsSL https://raw.githubusercontent.com/harveyrandall/bsky-cli/main/install.sh | sh
```

Verifies SHA256 checksums automatically.

## Build from source

```bash
git clone https://github.com/harveyrandall/bsky-cli.git
cd bsky-cli
corepack enable
yarn install
yarn build
yarn link:global
```
