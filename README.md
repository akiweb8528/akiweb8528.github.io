# akiweb8528.github.io

Public static hosting for machine-readable client documents.

- `oauth/muse-elevenlabs-client.json`: OAuth Client ID Metadata Document (CIMD)
  used as the `--oauth-client-id` when signing Muse in to the
  ElevenLabs hosted MCP server (`https://api.elevenlabs.io/v1/mcp`), whose
  authorization server supports CIMD but not dynamic client registration.
  It contains no secrets; it only names the client and its loopback
  redirect URIs.

Sign in again with:

```sh
muse mcp login elevenlabs \
  --oauth-client-id https://akiweb8528.github.io/oauth/muse-elevenlabs-client.json
```
