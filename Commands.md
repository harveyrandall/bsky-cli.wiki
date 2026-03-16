# Commands

For the full command reference with examples, see the [documentation site](https://harveyrandall.github.io/bsky-cli/commands/).

## Quick reference

| Category | Commands |
|----------|----------|
| **Feed** | `timeline` / `tl`, `stream`, `thread` |
| **Posting** | `post`, `reply`, `quote`, `create-thread`, `delete` |
| **Drafts** | `drafts list` / `ls`, `drafts show`, `drafts send`, `drafts delete` / `rm` |
| **Engagement** | `like`, `unlike`, `likes`, `repost`, `remove-repost` / `unrepost`, `reposts` |
| **Bookmarks** | `bookmarks create`, `bookmarks delete`, `bookmarks get` |
| **Social** | `follow`, `unfollow`, `follows`, `followers`, `block`, `unblock`, `blocks`, `mute` |
| **Discovery** | `search`, `search-users` |
| **Account** | `profile`, `profile-update`, `session`, `notifs`, `invite-codes`, `app-password`, `report`, `mod-list` |
| **Utilities** | `completions` |

## Threads

The `create-thread` command splits long text into a thread at sentence boundaries, or at manual split markers.

```bash
bsky create-thread "Your long text..."
bsky create-thread --stdin < essay.txt
bsky create-thread "Text..." --thread-label    # 🧵 1/N labels
bsky create-thread "Text..." --draft           # save without posting
bsky create-thread "Text..." --no-preview      # skip interactive preview
```

### Manual split markers

Use `///` to control exactly where posts are split:

```bash
bsky create-thread "First post /// Second post /// Third post"
```

Use `--split-on` to choose a custom delimiter:

```bash
bsky create-thread "Part A --- Part B" --split-on "---"
```

Each segment is trimmed and validated against the 300-grapheme limit. Empty segments are discarded.

### Features
- Automatic splitting at sentence > clause > word boundaries
- Manual splitting with `///` markers (or custom via `--split-on`)
- Interactive preview with edit/delete/confirm
- Partial failure recovery (remaining posts saved as draft)
- Media distribution across posts

## Drafts

Drafts are saved locally when posting fails or when `--draft` is used. Network drafts are offered for automatic sync next time you're online.

```bash
bsky drafts list
bsky drafts show <id>
bsky drafts send <id>
bsky drafts delete <id>
```

## Data storage

Session tokens are stored in platform-appropriate locations (never passwords):

| Platform | Default path |
|----------|-------------|
| **macOS** | `~/Library/Application Support/bsky-cli/` |
| **Linux** | `~/.config/bsky-cli/` |
| **Windows** | `%APPDATA%\bsky-cli\` |

Set `$XDG_CONFIG_HOME` to override on any platform. All session files use `0o600` permissions. OS keychain (macOS Keychain, GNOME Keyring, Windows Credential Manager) is used where available, with filesystem fallback.

## Global flags

| Flag | Description |
|------|-------------|
| `--json` | Output as JSON |
| `-p, --profile <name>` | Use a named profile |
| `-v, --verbose` | Verbose output |
| `--version` | Show version |
