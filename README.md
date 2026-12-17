# Auth0 MCP Code Mode demo: client metadata

`client.json` is a [Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) (CIMD).
Its URL is this client's `client_id` when it signs in to Auth0's hosted MCP server
(`https://mcp.auth0.com/mcp/management`) for a Code Mode benchmark on a Development tenant.

It holds no secrets: just a name, one local redirect URL and standard OAuth settings.
