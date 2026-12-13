---
name: afffast
description: Use the AffFast API to read conversions, clicks, programs, payouts and statistics from many affiliate networks, make tracked links, and manage webhooks and destinations. Use when the user asks about affiliate revenue, commissions, networks, links or this API.
---

# AffFast API

AffFast gives one API for the data of all affiliate networks of a workspace. This skill gives the rules of the API and the steps of the common tasks.

## Base URL and docs

- The base URL of the API is `https://api.afffast.com`. All paths start with `/v1`.
- The docs are at `https://docs.afffast.com`. The index for agents is `https://docs.afffast.com/llms.txt`.
- Read any docs page as Markdown. Add `.md` to its URL. Example: `https://docs.afffast.com/docs/quickstart.md`.
- The OpenAPI file is at `https://docs.afffast.com/openapi.yaml`.
- Replace the example hosts with the hosts that the user gives you.

## Authentication

- Send the API key in the header `Authorization: Bearer <key>`.
- Read the key from the environment variable `AFFFAST_API_KEY`. Never ask the user to paste a key into the chat. Never print a key.
- Never put a key in the URL. The API refuses it with `api_key_in_query`.
- A key has scopes. A read-only key cannot write. An error of the type `permission_error` means that the key cannot do the action.

## Test in a separate workspace

- An API key starts with `sk_`. It belongs to one workspace and reads only that workspace. An organization holds one or more workspaces.
- To test, use the key of a separate test workspace. Use the key of another workspace only when the user asks.
- The Sandbox Network (`"network": "sandbox"`) is a normal network that makes realistic fake data and changes the status of its conversions over time. Use it in the test workspace to try the API with no network account. Its connections and conversions do not count toward the plan limits.

## API conventions

- IDs have a prefix, for example `conv_...`, `conn_...`, `prog_...`, `site_...` and `link_...`. Each object has an `object` field.
- A list response has `object: "list"`, `data` and `has_more`. Use `limit` (1 to 100) and `starting_after=<last id>` to read the next page. Stop when `has_more` is `false`.
- Use `expand[]=program` to get a related object in place of its ID.
- Send `Api-Version: YYYY-MM-DD` to select a dated API version. Without it, the API uses the version of the workspace.
- Send an `Idempotency-Key` header on each `POST`. Use a new random value for each new action. On a retry, use the same value.
- Amounts are strings with 4 decimals. A conversion has the amounts in the source currency and in the currency of the workspace.
- All times are in UTC.
- An error response has `error.type`, `error.code`, `error.message` and `error.request_id`. Use `error.code` in your logic. Do not parse `message`. Do not retry a `4xx` error, except `429`: wait for `Retry-After` seconds.

## Common tasks

Check the key:

```bash
curl https://api.afffast.com/v1/networks/sandbox \
  -H "Authorization: Bearer $AFFFAST_API_KEY"
```

Connect the Sandbox Network:

```bash
curl -X POST https://api.afffast.com/v1/connections \
  -H "Authorization: Bearer $AFFFAST_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"network": "sandbox", "label": "My sandbox", "credentials": {"seed": "my-test-seed"}}'
```

List the newest conversions:

```bash
curl "https://api.afffast.com/v1/conversions?limit=3" \
  -H "Authorization: Bearer $AFFFAST_API_KEY"
```

Get a tracked link for a product URL (an AI shopping agent). Send your own name in `agent.name`, so the click and the sale show your agent. In an MCP client the tool is `resolve_product_link`:

```bash
curl -X POST https://api.afffast.com/v1/deeplinks/resolve \
  -H "Authorization: Bearer $AFFFAST_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"url": "https://shop.example/products/blue-hat", "agent": {"name": "shopper-bot"}}'
```

Share the `url` of the answer with the shopper. Do not change it. Tell the shopper that it is an affiliate link before or next to the link (use `disclosure`). When `status` is `no_program`, share the plain URL. Get the revenue of each agent with `GET /v1/stats?group_by=agent`. See `/docs/ai/agent-commerce.md`.

Get the revenue of each network for a month. `GET /v1/stats` needs a date range. Use `group_by` to get rows:

```bash
curl -g "https://api.afffast.com/v1/stats?date[gte]=2026-11-01&date[lte]=2026-11-30&group_by=network" \
  -H "Authorization: Bearer $AFFFAST_API_KEY"
```

Make a saved tracked link. This needs the scope `links:write`:

```bash
curl -X POST https://api.afffast.com/v1/links \
  -H "Authorization: Bearer $AFFFAST_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"program": "prog_...", "destination": "https://shop.example/products/boots", "site": "site_..."}'
```

Read all objects of a list with fetch:

```js
async function* listAll(path) {
  let startingAfter;
  while (true) {
    const url = new URL(`https://api.afffast.com${path}`);
    url.searchParams.set("limit", "100");
    if (startingAfter) url.searchParams.set("starting_after", startingAfter);
    const response = await fetch(url, {
      headers: { Authorization: `Bearer ${process.env.AFFFAST_API_KEY}` },
    });
    const page = await response.json();
    yield* page.data;
    if (!page.has_more) return;
    startingAfter = page.data.at(-1).id;
  }
}
```

To get conversions to test with, connect the Sandbox Network in a test workspace. See `/docs/connect/sandbox.md` and `/docs/organizations.md`.

## MCP server

The API also has an MCP server at `https://api.afffast.com/mcp`. Each tool is one API operation. The key decides which tools exist. See `/docs/mcp.md` and `/docs/ai.md`.

## Where to read more

- `https://docs.afffast.com/llms.txt` lists all pages as Markdown links.
- `https://docs.afffast.com/llms-full.txt` has all pages in one file.
- `/docs/quickstart.md`, `/docs/pagination.md`, `/docs/idempotency.md`, `/docs/versioning.md` and `/docs/errors.md` give the details of the rules above.
