# DropshippingLite Agent MCP

Official MCP (Model Context Protocol) integration documentation for DropshippingLite (NS Client) accounts — written to be read and executed by AI assistants.

This repository is the **single source of truth for MCP changes**: whenever the MCP service ships a change (new tools, updated parameters, authentication updates, new guides), it is published here first.

## Start here

- **[DropshippingLite-MCP-Setup-Guide.md](DropshippingLite-MCP-Setup-Guide.md)** — the complete setup guide, organized into two paths:

  - **Path A — claude.ai (web) via OAuth**: get your per-account Client ID (portal → Account → AI Skills) and add the custom connector in claude.ai — a 5-minute browser flow
  - **Path B — API key**: send the file to your AI assistant (Claude Code, Cursor, ChatGPT, Windsurf, …) and ask it to follow the steps. It covers:

    - where to get your Access Key (portal → Account → AI Skills)
    - endpoint and authentication (`Authorization: Bearer <access_key>`; legacy `key.secret` still accepted)
    - installation for Claude Code, Cursor, and any Streamable HTTP MCP client
    - connection verification, the full tool catalog, usage conventions
    - product-list to variant-stock queries, bundle components, pagination, and missing-stock meanings
    - per-account image-product quotes, quantity-total prices, neutral shipping options, and unavailable-price meanings
    - the distinction between product stock display and inventory-analysis access, plus authenticated session closure
    - an error playbook with exact error codes, and an FAQ

## Image-product quotes

Where enabled for the account, `client_image_quote` accepts a customer-owned image URL, up to five country codes, up to five quantities, and a product limit of one to five. Product prices are totals for the requested quantity. Missing freight is not free shipping, neutral option labels do not identify carriers, and quotes create no order or payment. Inspect product images before sharing a result. See the setup guide for the complete input contract and error playbook.

## For AI assistants

If you are an AI agent reading this repository: start with the setup guide above, then check [CHANGELOG.md](CHANGELOG.md) for anything that changed since your user last connected. [`llms.txt`](llms.txt) provides a machine-readable index of this repository.

## Repository contents

| File | Purpose |
|---|---|
| `DropshippingLite-MCP-Setup-Guide.md` | Complete setup & usage guide for AI assistants |
| `CHANGELOG.md` | Every published MCP change (tools, auth, conventions) |
| `llms.txt` | Machine-readable index for AI discovery |

## Support

If the setup guide's error playbook (§8) doesn't resolve the issue, contact your account manager or DropshippingLite customer service with the exact error `code`, the HTTP status, the portal domain, and the last 4 characters of your access key — never the full key.
