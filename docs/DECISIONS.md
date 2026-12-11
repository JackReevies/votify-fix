# Decisions

The decision log: what was decided, the problem it answered, when, and where to look for more. One entry
per decision, newest first. Entries are never deleted; a reversed decision stays, marked superseded.

**Adding one.** Any decision made in chat or in a spec that crosses files, or that could reasonably have gone
another way, gets an entry in the same commit, and the commit message names it (`D-001`). Code-level choices
a comment already explains do not belong here.

**Fields.** Feature · Status (active / superseded by D-n / reversed) · Problem · Decision · Rules out (when
useful) · Refs.

---

<a id="d-002"></a>
## D-002 · 2026-12-11 · A known-good set of TOTP secrets is bundled as the last resort

**Feature:** Spotify sign-in · **Status:** active · **Amends:** D-001, which ruled bundling out

**Problem.** The saved copy from D-001 lives in `~/.votify`, which a rebuilt container does not keep, so a
fresh install with every source down still could not sign in. The secrets rotate far less often than D-001
assumed: version 61, published in January 2026, was still accepted in December 2026.

**Decision.** `BUNDLED_SECRETS` in `votify/spotify_api.py` holds version 61 and is used when the configured
URL, the mirror and the saved copy all fail. Fetched secrets still win, so a rotation needs no release unless
the sources are down as well. Update the constant when a newer version is seen to work.

**Refs.** `votify/spotify_api.py`. Jack, chat 2026-12-11.

<a id="d-001"></a>
## D-001 · 2026-12-11 · The TOTP secrets come from a list of sources ending in a saved copy, not from one URL

**Feature:** Spotify sign-in · **Status:** active

**Problem.** Every run fetched the web player's TOTP secrets from `code.thetadev.de`. On 2026-12-11 that host
began answering 404 for everything, and every votify call failed before it reached Spotify: Vivy's trawler
reported a 404 for each artist and for Liked Songs. The dead URL was also saved in `~/.votify/config.ini`, so
a new default alone would not have been used.

**Decision.** `load_totp_secrets` tries the configured URL, then `DEFAULT_SECRETS_URL` (the GitHub mirror
`xyloflake/spot-secrets-go`), then `~/.votify/secrets.json`, which is rewritten after each fetch that works.
`secrets_url` is optional on `SpotifyApi`, so callers such as bun-spotify-streamer's `spotify_gql.py` carry
no URL of their own.

**Rules out.** A caller hard-coding a secrets URL. Bundling the secrets in the package: they rotate, and a
rebuild would be needed each time.

**Refs.** `votify/spotify_api.py`, `votify/cli.py`; bun-spotify-streamer D-001. Jack, chat 2026-12-11.
