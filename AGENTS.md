# Repository guidelines

tmux-mcp is an MCP server that gives agents a persistent tmux terminal a human can attach to. `README.md` is the product and setup doc: when behavior changes, update it in the same change.

## Commands

- `npm install` (also builds `dist/`), `npm run build`, `npm run lint`.
- `npm test` builds, then runs `node --test tests/*.test.js`. `npm run test:e2e` runs only `tests/e2e.test.js`.
- `npm run check` is typecheck plus tests. Run it before a release or before calling the repo ready; narrow changes need only the checks that cover them.
- Release: bump `version` in `package.json`, then push a matching `vX.Y.Z` tag. `.github/workflows/publish-npm.yml` checks the tag against the version and publishes `@gabrimatic/tmux-mcp` to npm.

## Rules

- Keep the MCP surface as explicit terminal operations, not one vague command runner, so each call can be validated on its own.
- Sessions run on a dedicated tmux socket by default, so the server never touches the user's own tmux sessions.
- Validate session names, targets, cwd roots, key names and capture limits. Safety and cwd policy live in `src/policy.ts`.
- Every session workflow keeps a human able to attach, because that is what the tool is for.
- `send_text` is real terminal input; document that risk wherever it is exposed.
- Never log secrets on purpose. Audit logs redact common token and key shapes.
- No assistant or provider identity in docs, commits, releases, comments or generated files.

## Tests

- Unit tests cover policy, validation and config.
- Integration tests use temporary tmux sockets and clean up their sessions.
- MCP tests use the stdio client and call real tools.
- When tmux is not installed, the tmux integration tests cannot run: say so instead of reporting a pass.
