> [!IMPORTANT]
> **Development has moved to [rbx-forge/kaji](https://github.com/rbx-forge/kaji/tree/main/tools/rbx-download).** This repository is archived. Its releases and documentation stay online, so existing installs and links keep working; new releases are published from kaji.

# rbx-download

Download Roblox assets by id from the command line: images, audio, meshes, models, animations, places, and more.

## Install

With [mise](https://mise.jdx.dev):

```bash
mise use --pin github:rbx-forge/rbx-download
```

Or with [Rokit](https://github.com/rojo-rbx/rokit):

```bash
rokit add rbx-forge/rbx-download
```

Either one pins the latest release in your project's config.

Or take a binary for your platform from the [releases page](https://github.com/rbx-forge/rbx-download/releases), which ships a `SHA256SUMS` alongside the archives, or build from source:

```bash
cargo install --git https://github.com/rbx-forge/rbx-download --locked
```

## Quick start

```bash
# Download one asset into ./downloads
rbx-download 123456789

# Several at once, into a chosen folder
rbx-download 123 456 789 -o assets

# From a file (format below)
rbx-download --file ids.txt

# A specific version, through Open Cloud (reads the key from RBX_API_KEY)
rbx-download 123456789 --asset-version 3
```

An ids file separates its ids with spaces, commas or newlines, and `#` starts a comment that runs to the end of the line, on a line of its own or after an id. Blank lines are fine:

```text
# hats for the lobby
1234567890, 1234567891
1234567892  # the one with the feather
```

With several ids, each one is attempted and reported on its own line. One that fails does not stop the others; the run ends with a count, and exits non-zero if any failed.

## Options

- `-f, --file <path>`: read additional asset ids from a file (format above)
- `-o, --output <dir>`: output directory (default: `downloads`)
- `--public`: force the public assetdelivery backend even when an API key is set
- `--type <id|alias>`: skip the economy metadata lookup by giving the asset type yourself. Aliases: `image`, `audio`, `mesh`, `lua`, `place`, `model`, `animation`, `video`, `font`
- `--asset-version <n>`: pin a specific asset version (Open Cloud only; requires an API key and exactly one id)
- `--raw`: don't dereference Animation wrappers to their KeyframeSequence
- `--force`: overwrite a file that is already there with different bytes (see [Filenames](#filenames))
- `--api-key <key>`, `-a`: Open Cloud API key, or `RBX_API_KEY`
- `--cookie <value>`: `.ROBLOSECURITY` cookie for the public backend, or `RBX_COOKIE`
- `--auto-cookie` / `--no-auto-cookie`: use a signed-in Studio's session without asking, or never look for one

## Backend selection

| Situation | Backend |
| --- | --- |
| No API key | Public `assetdelivery.roblox.com`, with an optional cookie |
| `--api-key` / `RBX_API_KEY` set | Open Cloud `asset-delivery-api` |
| `--asset-version <n>` given | Open Cloud (requires an API key) |
| `--public` given | Public, always |

The public backend fetches most publicly available assets without auth. A cookie extends its reach to assets your account can access. The Open Cloud backend uses your API key's permissions and is the only one supporting `--asset-version`. The key needs the `legacy-asset:manage` scope.

## The cookie

A `.ROBLOSECURITY` cookie is a full-account credential: more powerful than any API key, and not revocable per tool. So it is only ever used on the public backend, and only in this order:

1. `--cookie` or `RBX_COOKIE`, a value you chose. An empty `RBX_COOKIE=` means no cookie and stops here: Studio is not looked up.
2. A signed-in Roblox Studio on this machine, **if you say yes**. An interactive run asks once; a run with nowhere to ask (CI, a pipe, a cron job) refuses and says so. `--auto-cookie` is the standing yes, `--no-auto-cookie` the standing no.

When the Studio session is used, a line on stderr says so. The cookie is sent to two hosts, `assetdelivery` for the bytes and `economy` for the asset type behind the filename, and never written to disk.

Roblox may answer with a new cookie value. The rest of the run then sends the new one, kept in memory only, and one warning on stderr says that the stored cookie will expire: replace `RBX_COOKIE` (or what you pass to `--cookie`), or sign in to Studio again if it came from there.

## Filenames

Files are saved as `<id>_<sanitized name>.<ext>` (or `<id>.<ext>` when the name is unavailable). The extension comes from the asset's `AssetTypeId` via the economy details endpoint, unless `--type` was given, in which case no metadata lookup happens at all. A type nobody has measured is saved as `.bin` rather than under a plausible guess.

The filename does not carry the asset version, so two versions of one asset share a name. When the file is already there:

- with the same bytes, it is left alone and reported as `already there`, with or without `--force`;
- with different bytes, that asset is refused with the file's path, the other ids still download, and the run exits non-zero. `--force` overwrites it instead.

A file is written beside its name as `.<name>.<pid>.part` and moved into place once complete, so a download that fails or is interrupted never leaves a truncated file under the asset's name, and `--force` never destroys the file it was replacing. A run removes the part files older than a minute that a killed run left in the output directory, and only names of that shape for an asset id: another tool's partial download is never touched.

## Network

A connection gets 30 seconds to open, and the server 60 seconds of silence before the request is given up. There is no cap on the transfer as a whole, so a large asset on a slow link takes as long as it takes while its bytes keep arriving.

A request that meets a rate limit (429), a server error (5xx), a timeout or a failed connection is sent again, up to three more times, waiting 1, 2 and then 4 seconds, or as long as a rate limit says. A rate limit that asks for more than two minutes is reported rather than waited out. Every request is a download that changes nothing, so sending it twice is safe. A body that breaks off halfway is not retried: that asset fails and the others go on.

The API key and the cookie go only to the host they were given for. Asset delivery redirects to a CDN, and every hop that leaves that host is followed without them, including a later hop back to it. An error never prints the URL it was requesting, since a CDN location is a signed download link, nor the body of a refusal from a CDN or from wherever a redirect led, which can echo that signature. Other refusals show their status and the first 300 characters of their body.

## License

[MPL-2.0](LICENSE)
