# agent-ready — agent notes

Canonical agent file for this repo. Any harness that reads `AGENTS.md` (Codex,
Cursor, Copilot, Gemini CLI, Zed, Cline, Windsurf, …) gets it directly.

`agent-ready` makes a product usable by AI agents: connect a backend (Supabase),
introspect it, choose a capability manifest, deploy a gateway to your own
account — and the result is a live **remote MCP server** + REST API + CLI, on
*your* infrastructure, safe by default.

## Shape

- `packages/core` — introspection, manifest model, capability/guardrail logic.
- `packages/surface-mcp` — the MCP surface the gateway exposes.
- `packages/surface-ui` — the connect / capability-sheet UI.
- `packages/console` — the operator console + kill switch.
- `packages/adapter-supabase` — the first backend adapter (Convex later).
- `docs/manifest-spec.md` — the capability manifest contract.
- `docs/connect-your-agent.md` — per-harness connection guide (Claude.ai, Claude
  Code, Cursor, VS Code, Codex, generic `mcpServers`).

## Commands

```bash
npm install
# workspace scripts live in the root package.json (see it for the current set)
```

## Invariants (do not break)

- **Nothing is exposed by default.** Introspection ≠ exposure; writes are opt-in;
  auth tables, PII, secrets and payment fields stay locked.
- The generated gateway is a **bouncer, not a tunnel**: agents call named tools
  with schema-validated inputs; only manifest-declared columns are selectable.
  No raw SQL, no arbitrary filters, no `select *`.
- The capability manifest is the single source of truth for everything generated.
- Gateway keys are issued/revoked per agent; never log or commit a raw key.

## Harness support

Every generated gateway is a **remote MCP server** (streamable HTTP) at
`https://<your-gateway>/mcp`. Because the harness only changes *where* you register
it, the per-client snippets live in one place: `docs/connect-your-agent.md`. Add a
new client there — not inline in the UI copy — and keep the generic `mcpServers`
block as the fallback.
