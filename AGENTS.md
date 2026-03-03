# Documentation project instructions

## About this project

- SpongeWallet SDK documentation — early access docs for `@paysponge/sdk`
- Built on [Mintlify](https://mintlify.com), pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally

## Terminology

- **Agent** — an AI agent instance with its own wallets and API key
- **Master key** — user-scoped key (`sponge_master_...`) for creating agents programmatically
- **Agent key** — agent-scoped key (`sponge_test_...` or `sponge_live_...`) for wallet operations
- **Device flow** — OAuth flow where user approves in browser, SDK polls for token
- **Agent-first registration** — flow where agent + key are created immediately, user claims later
- **Claim** — user takes ownership of an agent created via agent-first registration
- **MCP** — Model Context Protocol, used to give Claude access to wallet tools
- **x402** — HTTP payment protocol (402 Payment Required → auto-pay → retry)
- Use "SpongeWallet" or "Sponge" not "MobWallet"
- Use `@paysponge/sdk` as the package name (not `@spongewallet/sdk`)

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise
- Code-first: show the code, then explain it
- Use sentence case for headings
- All code examples use TypeScript
- Use `npm install` in docs (not `bun add`)

## Content boundaries

- Document the SDK public API only, not backend internals
- Don't document internal admin endpoints or database schema
- Don't reference Figma, Sketch, or other design tools in placeholder content
