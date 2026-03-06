# FAQ

## How do I use an app password instead of my main password?

Go to [bsky.app/settings/app-passwords](https://bsky.app/settings/app-passwords) and create an app password. Use it with `bsky login` instead of your main password. App passwords can be revoked individually.

## Where are credentials stored?

In `~/.config/bsky/`. Each profile has its own file. Credentials never leave your machine.

## Can I use bsky-cli in CI/CD?

Yes. Set `BSKY_HANDLE` and `BSKY_PASSWORD` as environment variables. No interactive login needed.

```bash
BSKY_HANDLE=bot.bsky.social BSKY_PASSWORD=my-app-password bsky post "Build passed!"
```

## How do I pipe content into a post?

```bash
echo "Hello world" | bsky post --stdin
cat message.txt | bsky post --stdin
```

## How do I get JSON output?

Add `--json` to any command:

```bash
bsky tl --json | jq '.[0]'
```

## How do I stream with a filter?

```bash
bsky stream --pattern "keyword"
bsky stream --pattern "rust|go" --pattern-flags "gi"
```

## Something isn't working. How do I debug?

Add `--verbose` to see detailed output:

```bash
bsky tl --verbose
```

Include the full output when [filing an issue](https://github.com/harveyrandall/bsky-cli/issues).
