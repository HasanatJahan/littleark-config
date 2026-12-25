# Little Ark config

The remote config the Little Ark app reads, served by GitHub Pages at
`https://hasanatjahan.github.io/littleark-config/v1/config.json`.

Everything here is public. It holds no secrets and nothing about anyone: the app fetches this file
with no cookies, no identifiers and a fixed user agent (`LittleArk`), and only reads values from it.

## Rules

- Every value is checked by the app before it's used: unknown keys are ignored, values are clamped
  to the app's bounds, and a value that can't be read keeps the app's built-in default. A file that
  doesn't read at all is never used.
- Config can turn things off; it can't add or change words, rewards or rules.
- `schemaVersion` stays `"1.x"` in `v1/`. A format older builds can't read goes in a new folder
  (`v2/config.json`), and `v1/config.json` stays for them.
- Never move or rename this repo or its account, and don't add a custom domain: shipped apps read
  this address.
- A change reaches a phone within about an hour of the next time the app is opened, plus about 10
  minutes of GitHub Pages caching.

The keys, their defaults and bounds: `docs/REMOTE_CONFIG.md` in the app's repo.
