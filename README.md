# akiweb8528.github.io

Public static hosting for machine-readable client documents.

## ElevenLabs MCP login for Muse (CIMD)

The ElevenLabs hosted MCP server (`https://api.elevenlabs.io/v1/mcp`) uses an
authorization server that supports Client ID Metadata Documents (CIMD) but not
dynamic client registration. Muse 1.4.28 does not publish its own CIMD
document, so `muse mcp login elevenlabs` fails unless an explicit
`--oauth-client-id` (a CIMD URL) is supplied.

Muse also generates a redirect URI of the form
`http://127.0.0.1:<port>/oauth/callback/<random-token>`, with a new random
token on every login attempt. ElevenLabs matches the redirect URI exactly, so
a static CIMD document cannot list it in advance (verified 2026-12-10:
`Invalid redirect_uri`).

Working procedure, used for the current login:

1. Choose a fresh, unpublished document URL, e.g.
   `https://akiweb8528.github.io/oauth/muse-elevenlabs-client-<attempt>.json`.
2. Start the login with that URL and a fixed callback port, and read the
   printed authorization URL:
   `muse mcp login elevenlabs --oauth-client-id <URL> --callback-port 8765`
3. Publish a CIMD document at that URL whose `client_id` equals the URL and
   whose single `redirect_uris` entry is the exact `redirect_uri` from the
   authorization URL. Wait until the URL serves HTTP 200.
4. Open the authorization URL in a browser and approve. The browser returns
   to the Muse loopback listener, and the login completes.

- Current token set: issued for
  `oauth/muse-elevenlabs-client-a2.json` on 2026-12-10. Keep that file
  published: token refresh may fetch it again. Do not delete or rename it.
- `oauth/muse-elevenlabs-client.json` is the first static attempt and is not
  usable for a new authorization, for the random-token reason above.
- These documents contain no secrets; they only name the client and its
  loopback redirect URI.
