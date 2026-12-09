# BUILD REPORT — dealband

Clean-room rebuild of `com.findbroadbanddeals/broadband-deals` v1.0.0
(remote-only MCP server at `https://www.findbroadbanddeals.com/api/mcp/standard`), regenerated
2026-12-08 as a forwarding client for Publish Wave 36 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/dealband`
0.1.0, registry name `io.github.CloudCorpRecords/dealband`.

## Surface built

Full surface: **4 of 4 captured tools built**, no omissions.

| Tool | Required fields as served |
|------|---------------------------|
| `search_addresses` | postcode |
| `find_broadband_deals` | postcode |
| `check_if_overpaying` | postcode, monthly_bill, current_speed_mbps, current_provider |
| `get_deal_details` | deal_id |

Each served tool carries exactly the keys
`description, inputSchema, name, title`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/findbroadband-tools.json` by
`publish/wave36-work/gen_wave36.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 4 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://www.findbroadbanddeals.com/api/mcp/standard`.
- Env override `DEALBAND_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `dealband error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None.

<!-- VERIFICATION: completed by fill_report.py after prep + gates -->
