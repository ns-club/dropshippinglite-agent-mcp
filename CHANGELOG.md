# Changelog

All notable changes to the DropshippingLite MCP service and its published documentation are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are YYYY-MM-DD.

## [1.0.0] — 2026-11-26

### Added

- Initial publication of the MCP setup guide (`DropshippingLite-MCP-Setup-Guide.md`):
  - Setup for Claude Code, Cursor, and any Streamable HTTP MCP client
  - Single-key authentication: `Authorization: Bearer <access_key>` (legacy `access_key.secret` format continues to work)
  - Email-verification reveal flow for the masked Access Key on the portal (Account → AI Skills)
- Tool catalog (10 general tools): `dashboard_summary`, `orders_list`, `invoices_list`, `invoices_get`, `products_list`, `products_sku_prices`, `products_sku_price_filters`, `purchase_orders_list`, `sku_mappings_list`, `billing_logs_list`
- Per-account gated inventory tools (8 `inventory_*` tools, enabled per account; absent from `tools/list` for accounts without access)

### Notes

- The API is read-only; all tools are GET queries.
- Data coverage starts at 2026-03-01 (preview cutoff).
- Rate limits are per credential, per-minute window (typically 60 req/min); honor `Retry-After`.
