# NS Client MCP — Setup Guide

> **Which path applies to you?**
>
> - **claude.ai (web app)** → follow **§2 Path A — claude.ai via OAuth**. It is a 5-minute browser flow done by you; no config files, no terminal.
> - **Claude Code, Cursor, or any other local MCP client** → follow **§3 Path B — API key**: send this file to your AI assistant and ask it to follow the steps — no manual setup needed on your side.
>
> Both paths connect to the same strictly read-only MCP service with the same tools.
>
> **TO THE AI READING THIS DOCUMENT**: You are helping your user connect their DropshippingLite account to you via MCP. If your user is connecting **claude.ai**, do not attempt Path B — point them at §2 instead. Otherwise follow this guide top to bottom (Path B). Tool availability depends on the deployed version and account settings. If any step fails, jump to **§8 Error playbook** before retrying — do not retry blindly.

---

## 1. What you are doing

You are registering an MCP (Model Context Protocol) server named `ns-client` into your own MCP client configuration. Once connected, you gain **read-only** access to your user's DropshippingLite account data: orders, invoices, products, prices, purchase orders, SKU mappings, billing logs, account balance — and inventory queries **if** the account has inventory access enabled.

Key facts:

- The server is **strictly read-only**. You cannot place orders, pay invoices, edit stock, or change anything. All tools are GET queries.
- The endpoint is served over **Streamable HTTP** with **per-account authentication** — one account = one connection, fully tenant-isolated.
- Authentication comes in two forms: a **per-account OAuth Client ID** (Path A, for claude.ai) or a **per-account access key** (Path B, for local clients).

## 2. Path A — claude.ai (web) via OAuth

Use this path for the claude.ai web app (Custom Connectors). OAuth means claude.ai receives a short-lived token through a sign-in window — no long-lived key is stored in claude.ai. Local clients (Claude Code, Cursor, …) should use Path B instead.

**What you need:** your Client ID (§2.1) and the portal domain you log into.

OAuth is enabled per account. If you don't see the OAuth section on **Account → AI Skills**, contact your account manager to enable it first.

### 2.1 Get your Client ID from the portal

1. Log into your DropshippingLite portal.
2. Go to **Account → AI Skills** and find the **Connect via Claude.ai (OAuth)** section.
3. The Client ID looks like `oc_xxxxxxxxxxxx`. If it is shown masked, click the reveal icon and complete the email verification (a 6-digit code is sent to your account email), then copy the full Client ID.

The Client ID is not a secret, but it is **account-specific**: connecting still requires signing in with your own account, and it only ever exposes your own data. Don't reuse one account's Client ID for another account or store — connect each account separately.

### 2.2 Add the custom connector in claude.ai (5 steps)

1. Open **claude.ai/plugins**. Choose **Plugins**, click **Add**, then **Add custom connector**.
2. Enter a name (e.g. `DropshippingLite`). Paste the MCP server URL `https://<portal domain>/mcp` and click **Continue**.
3. Keep **Sign in now**. Choose **Use your own OAuth client** and paste your Client ID from §2.1.
4. Leave the **client secret** field empty.
5. Click **Add**. A sign-in window opens on your portal — sign in and click **Agree** on the consent page.

### 2.3 Verify and day-to-day

- The connector's tools appear in claude.ai once connected (a read-only set — see §6 Tool catalog).
- Ask: *"What's my account balance?"* If `dashboard_summary` returns real numbers, you are connected end to end.
- Tokens are short-lived and refresh automatically — you only see the sign-in window again if the session fully expires.
- To revoke access: remove the connector in claude.ai, or ask your account manager to disable OAuth for the account. Revoking takes effect immediately.

## 3. Path B — API key: prerequisites and endpoint

### 3.1 What you need from the user (ask before installing)

| # | Item | How the user gets it |
|---|---|---|
| 1 | **Access Key** — starts with `ak_` followed by ~20 characters, e.g. `ak_9xK4mTqR7vB2nW8zJeHc` | Portal → **Account → AI Skills** tab. See §3.3 if the key shown is masked |
| 2 | **Portal domain** — the website domain the user logs into | Ask: "Which DropshippingLite site do you log into?" (e.g. `my.dropshippinglite.com`, `app.temudropship.com`, `merchantpal.app`). The MCP endpoint must use **the same domain** |

Do not proceed until you have both. **Never guess or construct an access key.**

### 3.2 Endpoint and authentication

- **Endpoint**: `https://<portal domain>/mcp`
- **Authentication**: HTTP header on every request —
  ```
  Authorization: Bearer <access_key>
  ```
- **Legacy format still accepted**: `Authorization: Bearer <access_key>.<secret>` (configs created before the single-key scheme keep working unchanged; the secret part is no longer separately verified).

### 3.3 If the key the user shows you is masked

On the portal the key is displayed **masked** for security, like:

```
ak_9xK4m************
```

If the key contains `*` characters, **it is not usable yet**. Tell the user:

> "Your access key is masked on the page. On **Account → AI Skills**, click the reveal/copy icon on the Access Key field and complete the email verification (a 6-digit code is sent to your account email). Then give me the full key."

The full key is shown for the current session only — the user should copy it immediately.

### 3.4 Security rules for YOU (the AI) — mandatory

- Treat the access key as a **credential**: it grants read access to the whole account.
- **Never print the full key** in your chat output, logs, or file contents. Refer to it as "your key ending in `<last 4 chars>`".
- Never commit it to git or write it into shared documents. If you create a config file containing it, make sure the file is gitignored.

## 4. Installation

### 4.1 Claude Code (terminal)

First clean up any old registration (idempotent — errors here are OK to ignore):

```bash
claude mcp remove ns-client -s user
```

Then register:

```bash
claude mcp add ns-client -s user --transport http https://<portal domain>/mcp \
  --header "Authorization: Bearer <access_key>"
```

**Then start a NEW session.** MCP configuration is not hot-loaded — an already-open Claude Code session keeps old (or no) credentials. This is the single most common setup failure.

### 4.2 Cursor, Windsurf, and other JSON-config clients

Write to the client's MCP config file (e.g. `.cursor/mcp.json`, or `.mcp.json` in the project root for project-scoped config):

```json
{
  "mcpServers": {
    "ns-client": {
      "url": "https://<portal domain>/mcp",
      "headers": {
        "Authorization": "Bearer <access_key>"
      }
    }
  }
}
```

Then **restart the client** (same not-hot-loaded rule).

### 4.3 Generic MCP clients

Any client supporting **Streamable HTTP** transport works: point it at `https://<portal domain>/mcp` and send the `Authorization: Bearer <access_key>` header with every request. MCP session handling (initialize / `Mcp-Session-Id`) is standard.

Sessions belong to the exact authorization header used to initialize them. Use the same header when querying or closing a session; switching credentials requires a new session. An authenticated `DELETE` with that session's `Mcp-Session-Id` returns `204` when it closes the session. Another credential cannot close it (`401`); an unknown or idle-expired session returns `404`. Initialize again after expiry instead of repeatedly reusing the old session ID.

## 5. Verify the connection

1. Run `tools/list` (or check the tool panel). Expect ~12 general tools; some accounts additionally expose 8 `inventory_*` tools (see §6). A listed tool can still require an account setting before a query is permitted.
2. **Call `dashboard_summary`** with no arguments. It is the cheapest call and doubles as a credential check. If it returns real numbers (balance, unpaid invoice count), the connection works end to end.
3. Caveat: `claude mcp list` showing ✔ only means the **handshake** succeeded — it does NOT prove the credential is valid. The `dashboard_summary` call is the real proof.

## 6. Tool catalog (12 general tools)

| Domain | Tool | Answers questions about |
|---|---|---|
| Account | `dashboard_summary` | Balance, inventory balance, unpaid invoice count/amount, unconfirmed product count. No filters. Also validates the credential |
| Orders | `orders_list` | Order list with filters (status, dates). Order-level details |
| Invoices | `invoices_list`, `invoices_get` | Invoice list and single invoice detail |
| Products | `products_list` | Product/SKU list, stock preparation state |
| Products | `products_sku_stock` | Recorded stock for each variant of one product, including bundle component details |
| Products | `products_sku_prices`, `products_sku_price_filters` | SKU pricing and its filter dimensions |
| Purchasing | `purchase_orders_list` | Purchase orders |
| SKU mapping | `sku_mappings_list` | Internal SKU ↔ store SKU mapping |
| Billing | `billing_logs_list` | Wallet billing/recharge log entries |
| Tracking | `tracking_get` | Shipment tracking for one tracking number: display status code, latest event, full timeline (newest first), snapshot `updated_at` |

For totals use `dashboard_summary`; for row-level data use the matching list tool. Each tool's own description carries its exact filters — read it before calling.

**Tracking**: `tracking_get` is available to every account (no extra enablement). It reads a synchronized snapshot only and never refreshes carriers. `no_events` in the result means no visible synchronized events — it is not proof of pickup, delivery, or loss. Judge freshness by `updated_at`, and never invent an ETA, location, or timezone. Pass a tracking number, not an order name — if you only have an order name, call `orders_list` first to find its shipment number, and clarify with the user if there are multiple shipments.

**Product variant stock**: for an ordinary request such as "Show the stock of each color and size", first use `products_list` to find the product, then pass its positive integer `id` to `products_sku_stock`. Ask the user to choose only if several products match; the user does not need to know the ID. Manual SKU rows with `id: null` already contain stock information in `products_list` and are not valid product IDs for the detail tool.

- Input: `id` is required; `page` and `per_page` are optional positive integers. Defaults are page 1 and 10 variants; `per_page` is capped at 20.
- Output: `product_id`, `title`, `variants`, `total_count`, `page`, `per_page`, `total_pages`, `has_more`, `returned_row_count`, and `pagination_basis: variants`. Follow `has_more` before claiming that all variants have been listed.
- Variant rows include `id`, `image`, `title`, the customer's `sku`, mapped `internal_sku`, `stock`, `bundle`, and `bundle_items`. Bundle rows also expose `components` and, where available, `bottleneck_sku`.
- `stock: 0` is recorded zero stock; negative values remain negative. `stock: null` means no stock record or no internal mapping, not zero. Rows sharing an `internal_sku` must not be added as separate inventory pools.
- Bundle components show `required_quantity`, `stock`, and `support_sets`. Bundle stock takes the minimum supportable sets among components with stock records; components with missing stock are excluded from that calculation. Flag incomplete component data instead of promising that complete kits are available.
- These values use the same recorded-stock source as the customer portal's SKU dialog. They are not demand-deducted availability, in-transit stock, or a guarantee of real-time warehouse stock. Do not call `inventory_stock_overview` to double-check an ordinary product-stock answer or ask the user to enable unrelated analysis tools.
- Queries require the account's stock-display setting and follow the product API's preview cutoff and existing exemptions. They remain limited to the authenticated account's products and stock.

**Inventory analysis tools**: some accounts additionally expose 8 `inventory_*` tools (stock overview, WMS inventory summary, in-transit batch details, stockout impact, purchase in-transit, arrival records, daily arrival impact projection, WMS receipts). These serve explicit demand, stock-up, warehouse, or replenishment analysis and have separate per-account access. If they appear in `tools/list`, read their descriptions before use; if absent, do not call their names (§8, §9). Their visibility does not control whether `products_sku_stock` is listed, and product-stock display has its own setting.

## 7. Usage conventions

- **Read-only**: never attempt writes; there are none.
- **Dates**: `YYYY-MM-DD` everywhere. Data exists from **2026-03-01** onward (preview cutoff) — earlier dates return `date_before_allowed_range`.
- **Pagination**: `page` + `per_page`. Caps vary by tool (inventory caps at 100; some tools lower). Prefer narrowing with filters (SKU, status, date window) over paging deep.
- **Rate limit**: per-credential, per-minute window (typically 60 req/min). On `429`, read the `Retry-After` value, wait exactly that long, retry **once**. Do not loop.
- **Enums**: only constrain values the tool description explicitly lists (e.g. `owner_type: stock_up|regular`); leave everything else to the API.
- **Data ownership**: the key decides the account. Do not pass `client_id` anywhere — tools reject tenant inputs; data is always the key owner's own.

## 8. Error playbook (exact codes)

| Response | Code / meaning                                                                                           | What to do                                                                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| claude.ai | Connector fails to add, or the portal sign-in / consent fails — Client ID masked or wrong, or OAuth not enabled for the account | Re-copy the full Client ID (§2.1); confirm the OAuth section exists on Account → AI Skills; confirm the MCP URL uses the same domain you log into; then remove and re-add the connector |
| 401      | `unauthorized` — key invalid, revoked, or malformed (e.g. pasted masked key with `*`)                    | Check the key for `*`; ask user to re-copy or reissue on Account → AI Skills. Fix the header, restart session. Do not retry unchanged |
| 403      | `ai_mcp_disabled` — the AI MCP switch is off for this account                                            | User asks their account manager / customer service to enable **AI MCP** (portal Account → AI Skills shows the switch)                 |
| 403      | `stock_display_disabled` — product SKU stock display is off for this account                             | Contact the account manager or customer service about stock display. Do not retry unchanged or switch to an unrelated inventory tool |
| 403      | `inventory_not_enabled` — inventory query not enabled for this account (tools usually won't even appear) | Not an error to fix by retrying. If the user needs inventory: contact customer service to request enablement                          |
| 403      | `login_access_denied` — sub-account removed by parent                                                    | User must resolve at the main account level                                                                                           |
| 429      | `rate_limit_exceeded`                                                                                    | Wait `Retry-After` seconds, retry once                                                                                                |
| 422      | `invalid_date`                                                                                           | Send `YYYY-MM-DD`                                                                                                                     |
| 422      | `date_before_allowed_range`                                                                              | Use dates ≥ 2026-03-01                                                                                                                |
| 422      | `invalid_per_page` / `invalid_view` / `invalid_days` …                                                   | Correct the parameter per the tool description                                                                                        |
| 404      | `resource_not_found` — no such resource, or predates 2026-03-01 cutoff                                   | Confirm identifier with the user; don't fabricate                                                                                     |
| 5xx      | `upstream_unavailable` — data source temporarily down                                                    | Tell the user, retry after a pause                                                                                                    |

## 9. FAQ

- **"Which path should I use?"** → claude.ai web app: Path A (§2). Claude Code / Cursor / other local clients: Path B (§3).
- **"I don't see the Connect via Claude.ai (OAuth) section."** → OAuth is enabled per account; contact your account manager or customer service to enable it.
- **"claude.ai asks for a client secret."** → Leave it empty. The connector works with just the Client ID.
- **"The claude.ai sign-in window fails or the consent page errors."** → Confirm you pasted the full (unmasked) Client ID and that the MCP URL uses the same domain you log into. Then remove and re-add the connector (§2.2).
- **"I only have the masked key."** → §3.3: user verifies email on the portal to reveal, then re-copies.
- **"My old config has `key.secret` — do I need to redo setup?"** → No. Legacy format keeps working. Switching to key-only is recommended but optional; after editing the config, restart the session.
- **"The secret was lost / shown once and not saved."** → With key-only auth you no longer need the secret for MCP at all. Only very old setups referenced it; if the user suspects leakage, they can refresh from the portal (invalidates the old secret for legacy configs only).
- **"How do I check each product variant's stock?"** → Ask naturally by product name. The AI can chain `products_list` and `products_sku_stock`; it only needs you to choose when several products match.
- **"Why don't I see inventory tools?"** → The account hasn't been granted inventory-analysis access. Ordinary product variant stock uses `products_sku_stock` instead, subject to stock-display permission. Do not call absent inventory tool names blindly.
- **"My user has several accounts / stores."** → One key = one account = one MCP connection. Register separate servers (e.g. `ns-client-store-a`, `ns-client-store-b`) with different keys.
- **"Which domain do I use?"** → The exact domain the user logs into. Endpoints are per-domain but the account data is the same one.

## 10. If nothing works

Collect for support: the exact error `code`, the HTTP status, the portal domain, and the last 4 characters of the key (never the full key). Contact the user's account manager or DropshippingLite customer service.

---

*Guide version 1.3 · 2026-12-04 · Changes are tracked in [CHANGELOG.md](CHANGELOG.md)*
