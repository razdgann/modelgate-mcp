---
name: modelgate-gateway
description: Run chat completions through the ModelGate LLM gateway and read the project's models, usage, cost and request records. Use when the user has a ModelGate API key (mg_...) or asks about their ModelGate spend.
---

# ModelGate gateway

ModelGate is an OpenAI-compatible LLM gateway at `https://gw.modelgatehq.com/v1` in front of OpenAI, Anthropic, Google Gemini and Azure OpenAI. Every call is logged and priced.

## Before you start

You need a ModelGate API key (`mg_...`), ideally an **Integration (MCP / agents)** key. Read it from the environment (for example `MODELGATE_KEY`); never ask the user to paste it into chat and never print it. If there is no key, tell the user to create one at https://modelgatehq.com/dashboard/api-keys (see https://modelgatehq.com/auth.md).

Send the key as `Authorization: Bearer $MODELGATE_KEY` on every request.

## Steps

1. Confirm the key: `GET /v1/me`. It returns the project and the key's scopes.
2. Pick a model: `GET /v1/models?available=true`. Only use a model marked `available`.
3. Run a completion:

   ```bash
   curl -sS https://gw.modelgatehq.com/v1/chat/completions \
     -H "Authorization: Bearer $MODELGATE_KEY" \
     -H "Content-Type: application/json" \
     -H "X-ModelGate-Source: agent-skill" \
     -d '{"model":"gpt-5","messages":[{"role":"user","content":"Hello"}]}'
   ```

   Add `"provider": "ANTHROPIC"` (or `GEMINI`, `AZURE_OPENAI`) to target another provider; messages must already be in that provider's format.

4. Report cost: `GET /v1/usage?group_by=model` (default window: last 30 days; `from`/`to` accept ISO dates).
5. Debug a call: `GET /v1/requests/{id}` with the `x-modelgate-request-id` response header. Returns metadata only, never prompts or responses.

## Errors

Errors are JSON with an `error` code. `401 invalid_api_key`: bad or revoked key. `403 insufficient_scope`: the key lacks `required_scope`. `402 monthly_quota_exceeded`: the project hit its spend cap; tell the user. `429 rate_limited`: wait `retry-after` seconds. `502 provider_error`: retry only if `retryable` is true.

Full reference: https://modelgatehq.com/docs.md and https://modelgatehq.com/openapi.json
