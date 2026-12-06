# AGENTS.md

Instructions for AI coding agents working on this repository. For humans, start with
[README.md](README.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## What this is

`modelgate-mcp` is the official Model Context Protocol server for [ModelGate](https://modelgatehq.com),
an OpenAI-compatible LLM gateway. It exposes five tools (`modelgate_chat`, `modelgate_chat_stream`,
`modelgate_models`, `modelgate_usage`, `modelgate_request`), resources and prompts over two transports:
stdio (default) and Streamable HTTP (`modelgate-mcp http`). It is published to npm as `modelgate-mcp`.

## Commands

Node 22.12 or newer (`.nvmrc` pins 22). Run from the repo root:

```bash
npm install
npm run build          # clean, tsc -p tsconfig.build.json, postbuild → dist/
npm run typecheck      # tsc --noEmit
npm run lint           # eslint .
npm run format:check   # prettier --check .
npm test               # vitest: unit + integration, against a mock ModelGate gateway
npm run test:e2e       # builds, then drives dist/cli.js over stdio and HTTP
npm run check:package  # publint, attw, and tarball contents check
npm run verify         # all of the above; run before declaring a change done
```

`npm run test:live` hits a real gateway and needs `MODELGATE_KEY`. Do not run it unless the user
gives you a key in the environment, and never put a key in a command line you echo or commit.

## Layout

```
src/
  cli.ts          CLI entry (bin): stdio | http | check | --help | --version
  index.ts        Programmatic API
  server.ts       MCP server factory (one instance per stdio connection / HTTP request)
  version.ts      PACKAGE_NAME and VERSION (must match package.json; a unit test checks)
  config/         Env + programmatic config and validation (all MODELGATE_* variables)
  transports/     stdio.ts, http.ts
  tools/          chat.ts (chat + stream), read.ts (models, usage, request), context.ts
  resources/      modelgate://models, integration, requests/{id}
  prompts/        investigate_request, usage_report, compare_models
  modelgate/      client.ts (HTTP), api.ts (typed endpoints), sse.ts, retry.ts, attribution.ts
  schemas/        Zod input/output schemas
  errors/         Error codes, ModelGate → MCP error mapping, tool error results
  security/       baseUrl.ts, remoteAuth.ts, rateLimit.ts
  logging/        logger.ts, redact.ts
tests/            unit/, integration/, e2e/, helpers/ (mock gateway, MCP harness)
scripts/          Build helpers, package check, live E2E
```

New tools need a Zod schema in `src/schemas/`, registration in `src/tools/`, tests in
`tests/unit` or `tests/integration`, and an entry in `docs/TOOLS.md` and the README.

## Rules

- **The server is a thin adapter. ModelGate decides authorization.** Do not add access checks,
  scope logic, tenant filtering or caching of authorization decisions here. Each server instance is
  bound to exactly one ModelGate credential (the configured `MODELGATE_KEY`, or in HTTP passthrough
  mode the caller's own key), and ModelGate enforces scopes and project isolation. Surface
  ModelGate's errors through `src/errors/map.ts` instead of reinterpreting them.
- **Never log keys.** Never log, echo, return or embed in an error a ModelGate key (`mg_…`), bearer
  token or provider key. Log only through `src/logging/logger.ts`, which scrubs output via
  `src/logging/redact.ts`; register any new secret value with `registerSecret`. Prompt and response
  content is not logged unless `MODELGATE_LOG_CONTENT=true`. Tests must not contain real keys.
- **stdout belongs to the MCP protocol** in stdio mode. Logs go to stderr; `no-console` is enforced
  by ESLint for `src/`.
- Keep the remote server closed: every HTTP request needs a bearer credential, plus the existing
  Host/Origin checks, rate limits and body limits. Do not loosen `src/security/` without a test
  showing the new behavior.
- `MODELGATE_BASE_URL` stays https-only (loopback `http://` excepted) with no credentials, query or
  path, and redirects refused.
- Document only what the code does. If you change behavior, update README.md, `docs/` and
  CHANGELOG.md in the same change.
- Releases: bump `version` in both `package.json` and `src/version.ts`; publishing happens from a
  `v*` tag in GitHub Actions. Do not run `npm publish` yourself.
