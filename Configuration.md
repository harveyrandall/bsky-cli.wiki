# Configuration

## Environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `BSKY_HANDLE` | Bluesky handle | — |
| `BSKY_PASSWORD` | App password | — |
| `BSKY_HOST` | PDS host URL | `https://bsky.social` |
| `BSKY_BGS` | BGS host URL | `https://bsky.network` |
| `BSKY_PROFILE` | Profile name | — |

## Precedence

CLI args > environment variables > config file.

## Profiles

```bash
bsky login alice.bsky.social -p personal
bsky login bob.bsky.social -p work
bsky tl -p personal
bsky -p ? tl   # list profiles
```

See the [full configuration guide](https://harveyrandall.github.io/bsky-cli/configuration/) for more details.
