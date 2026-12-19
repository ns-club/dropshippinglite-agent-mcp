# Changelog

All notable changes to the DropshippingLite MCP service and its published documentation are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are YYYY-MM-DD.

## [1.4.0] — 2026-12-19

### Added

- `client_image_quote`: account-enabled, read-only image-product quoting with a one-to-five product limit, up to five country codes and five quantities, and explicit quantity-total prices.
- Guidance for unavailable freight/prices, service-owned neutral shipping labels, minimum-order references, visual image review, and image-quote access and timeout errors.

### Changed

- Clarified that image quoting uses a read-only POST rather than GET, and that optional feedback submission requires the customer's explicit approval and does not change orders, payments, or stock.
- Updated the tool catalog, index summaries, and setup-guide version; replaced an access-key example with an unmistakable placeholder.

## [1.3.0] — 2026-12-04

### Added

- `products_sku_stock` in the general tool catalog, with product-list chaining, variant pagination, recorded-stock meanings, bundle component fields, and the `stock_display_disabled` error.

### Changed

- Distinguished ordinary product variant stock from separately enabled inventory-analysis tools; clarified manual SKU rows with no product ID and avoided interpreting missing stock as zero.
- Documented same-credential session ownership for HTTP `DELETE`, successful closure (`204`), credential mismatch (`401`), and unknown or idle-expired sessions (`404`).

## [1.2.0] — 2026-12-02

### Added

- **claude.ai (web) connection path via OAuth Custom Connector** (guide Path A): per-account Client ID revealed on the portal (Account → AI Skills, email verification for the masked value), then a 5-step connector setup in claude.ai — "Use your own OAuth client", client secret left empty, portal sign-in and consent. Short-lived tokens with automatic refresh; per-account enablement (contact the account manager if the OAuth section is not visible).
- The setup guide is now organized into two paths: **Path A — claude.ai via OAuth** and **Path B — API key for Claude Code / Cursor / generic Streamable HTTP clients** (Path B behavior unchanged).

## [1.1.0] — 2026-11-30

### Added

- `tracking_get` general tool (now 11 general tools): read-only shipment tracking for one customer-visible tracking number — returns the display status code, latest event, full timeline (newest first), and the snapshot `updated_at`. Pass a tracking number, not an order name (resolve order names via `orders_list` first). The tool reads a synchronized snapshot only and never refreshes carriers; `no_events` means no visible synchronized events, not proof of pickup, delivery, or loss.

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
