# dealband

UK broadband deals by address: published deals, address search and overpay check. dealband is a local forwarding client for the hosted MCP service at www.findbroadbanddeals.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_addresses`** — Use when you have a UK postcode and need the exact property (broadband availability differs per property). Required: `postcode`.
- **`find_broadband_deals`** — Use when the user wants broadband deals, offers or packages available where they live. Required: `postcode`.
- **`check_if_overpaying`** — Use when the user asks whether their CURRENT broadband bill or plan, or a RENEWAL or retention offer their provider quoted, is expensive, competitive or worth switching from. Required: `postcode`, `monthly_bill`, `current_speed_mbps`, `current_provider`.
- **`get_deal_details`** — Use when the user asks for more detail about ONE specific deal already returned by another tool: setup costs, price-rise terms, what happens after the intro period and availability at their address. Required: `deal_id`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/dealband mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "dealband": {
      "command": "npx",
      "args": ["-y", "@reneturcios/dealband", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/dealband
docker run --rm ghcr.io/cloudcorprecords/dealband search_addresses '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
dealband search_addresses '{"postcode":"test postcode"}'
dealband find_broadband_deals '{"postcode":"test postcode"}'
dealband --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `DEALBAND_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.findbroadbanddeals.com/api/mcp/standard`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so dealband sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `dealband error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
