# grafana-mcp

One shared [Grafana MCP server](https://github.com/grafana/mcp-grafana) on homeauto, so Claude
Code sessions connect to it over HTTP instead of each spawning their own copy. It talks to
`https://grafana.viewpoint.house` with an Editor service-account token, so write tools
(creating and updating dashboards) are enabled.

Endpoint: `https://grafana-mcp.viewpoint.house/mcp` (streamable-http). HTTPS only; there is no
port 80 router.

## Protection

- Traefik `ipallowlist` middleware: only `172.24.32.0/24` (LAN) and `100.64.0.0/10` (Tailscale)
  reach the container; anything else gets 403 from Traefik.
- mcp-grafana's own caller auth: requests to `/mcp` without `Authorization: Bearer
  <MCP_GRAFANA_SERVER_TOKEN>` get 401.
- The container refuses to start unless both tokens are at least 16 characters from
  `[A-Za-z0-9_-]` and are not the `grafana-mcp.env.example` placeholders. mcp-grafana would
  otherwise serve `/mcp` with no caller auth on an empty or whitespace token, and Komodo
  passes a missing Variable through as the literal `[[...]]`. Generate the server token with
  `openssl rand -hex 32` (base64 output contains `+/=` and is refused).
- The allowlist only applies through Traefik: containers on `traefik_proxy` can reach
  `grafana-mcp:8000` directly and face only the bearer check. Clients on homeauto itself (or in
  its containers) arrive from a Docker bridge address and get 403.
- `--allowed-hosts` makes mcp-grafana reject any Host header other than
  `grafana-mcp.viewpoint.house`.

## Setup

1. In Grafana, create a service account with the **Editor** role and a token for it.
2. In Komodo, create secret Variables:
   - `GRAFANA_MCP__GRAFANA_SERVICE_ACCOUNT_TOKEN`: the Grafana token.
   - `GRAFANA_MCP__MCP_GRAFANA_SERVER_TOKEN`: a random string (`openssl rand -hex 32`).
3. Deploy the `grafana-mcp` stack in Komodo (`deploy = true`; Komodo writes `.env` from the
   Variables, see `grafana-mcp.env.example`).
4. Rerun `elk-stack/apm-custom/service-map.sh` so the new Traefik service maps to its container.

## Client

```bash
claude mcp add --transport http grafana https://grafana-mcp.viewpoint.house/mcp --header "Authorization: Bearer <MCP_GRAFANA_SERVER_TOKEN>"
```

Add `--scope user` to make it available in every project.
