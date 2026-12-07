# Changelog

## [Unreleased]

## [0.4.3] - 2026-12-07

### Security

- `serde_json` 1.0.157, for RUSTSEC-2026-0649 (a `RawValue` deserialized from a map skipped JSON
  validation) and RUSTSEC-2026-0650 (parsing untrusted input could overflow the stack).

## [0.4.2] - 2026-11-30

### Fixed

- **`RBX_COOKIE=` (or `--cookie ""`) sends no cookie.** Built on rbx-core 0.5.2: an empty or blank value is no cookie, as documented, and still keeps a signed-in Studio out. It used to go out as a `.ROBLOSECURITY=` header with no value.

## [0.4.1] - 2026-11-30

### Fixed

- **`RBX_API_KEY` set but empty, or only whitespace, is no key.** It picked the Open Cloud backend, which Roblox then refused with a 401 "Missing API Key Header". The public backend stays the default, as with no key at all, and `--asset-version` asks for a key by name.
- Built on rbx-core 0.5.1: a `Set-Cookie` that deletes the session cookie with its expiry time glued to the zone (`00:00:00GMT`) is no longer taken for a rotation.

## [0.4.0] - 2026-11-30

### Changed

- **The public backend follows a session cookie that Roblox rotates during a run.** Roblox may answer a request with a new `.ROBLOSECURITY` value (`Set-Cookie`), and the old one can then be refused. Built on rbx-core 0.5.0, the rest of the run sends the new value, and one warning on stderr says what to do: a cookie passed with `--cookie` / `RBX_COOKIE` will expire and has to be replaced with a fresh one, and a cookie read from Roblox Studio may expire, so sign in to Studio again if requests start failing. A new value is taken only from the answer to a request that carried the cookie, and a deletion is ignored. The value is never printed, logged or written anywhere.

- **A cookie pasted as a whole browser `Cookie` header is accepted.** A `--cookie` / `RBX_COOKIE` value copied with the other cookies around it (`a=b; .ROBLOSECURITY=<value>`), or with the name in another case or with spaces around it, is now reduced to its `.ROBLOSECURITY` value. Before, it gained a second `.ROBLOSECURITY=` prefix and Roblox refused it.

## [0.3.0] - 2026-11-30

### Changed

- **Certificates are checked by the operating system's verifier.** Built on rbx-core 0.3.0 and reqwest 0.13: TLS is still rustls over the OS trust store, but a server's certificate now goes through the platform verifier (rustls-platform-verifier) rather than being checked against the roots read out of the store, so Windows and macOS apply their own checks to it, and no longer read a CA from `SSL_CERT_FILE` or `SSL_CERT_DIR`: install it in the system store (the Windows certificate store, the macOS Keychain). Linux still reads both variables. The crypto underneath is aws-lc-rs rather than ring. The proxy still comes from `HTTPS_PROXY` and the other environment variables only.

## [0.2.1] - 2026-11-11

### Security

- **A redirect that names no location to follow is reported by its status, without its body.** The body was shown when the asset-delivery lookup answered with it, and the body of a redirect often repeats its target, which can be a signed download link.

## [0.2.0] - 2026-11-10

### Fixed

- A wait before a retry says what Roblox answered: a rate limit after a 429, the status after a 5xx.
- An ids file takes the comments its help describes: `#` starts a comment that runs to the end of the line, on a line of its own or after an id, words and all. An id that does not parse is reported with its line number.
- A download does not write over a file that is already there. The same bytes are left alone and reported as `already there`. Different bytes, such as another version of the same asset under the same name, refuse that asset with the file's path, and the run exits non-zero once the other ids are done. `--force` overwrites different bytes, and still leaves the same ones alone. A file of another size is known to differ without being read.
- A download that fails or is interrupted halfway leaves no truncated file under the asset's name, and under `--force` the file it was replacing stays whole. Each file is written beside its name as `.<name>.<pid>.part`, created fresh rather than through whatever link was at that name, flushed to disk, and moved into place once complete. Without `--force` it takes its name with a hard link, which refuses a file that appeared meanwhile, and falls back to a check and a rename only on a file system without hard links; part files a killed run left behind are removed by the next run once they are a minute old. Only part names this tool makes, `.<id>_<name>.<ext>.<pid>.part` or `.<id>.<ext>.<pid>.part`, are ever removed.
- A large asset on a slow link is not cut off while its bytes keep arriving: a connection gets 30 seconds to open and the server 60 seconds of silence, with no cap on the transfer as a whole.
- A rate limit, a server error, a timeout or a failed connection does not fail an asset on the first try. The request is sent again up to three times with backoff, or after as long as a rate limit asks for. A rate limit that asks for more than two minutes fails the asset with how long it asked for.
- A failed asset's line shows the whole error on one line: the endpoint's sentence, then the status, and the first 300 characters of the body where the body says something the sentence does not. A refusal from a CDN, or from wherever a redirect led, shows its status only.

### Security

- The API key and the cookie go only to the host they were given for. Redirects are followed one hop at a time, and the credential goes along only while every hop stays on that host, so a redirect to a CDN or anywhere else is followed without it.
- An error does not print the URL it was requesting, nor the body of a CDN's refusal. A CDN download location is a signed link, usable by anyone who reads it in a terminal or a CI log, and an S3-style refusal echoes the signature and what it signed.
- Release archives carry a build provenance attestation: `gh attestation verify <zip> --repo rbx-forge/rbx-download`. The build jobs run with read access only, and the publishing job alone may write.

## [0.1.0] - 2026-11-08

First release as a standalone tool.

- Downloads assets by id through the public `assetdelivery` endpoint, or through Open Cloud whenever an API key is available.
- `-a` is short for `--api-key`.
- `--asset-version <n>` pins a version on the Open Cloud backend. `--version` prints the tool's own version.
- The Studio cookie is used only after a yes: asked once on an interactive run, refused on a non-interactive one, `--auto-cookie` and `--no-auto-cookie` as the standing answers.
