# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.idevice/wearables MCP server (v2.7.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `should_i_buy`, `check_deal`, `pick_between`, `find_best_device`, `whats_coming`, `get_product_news`, `list_products`, `get_product`, `get_product_facts`, `compare_products`, `get_compatibility`, `get_reports`, `search_reports`, `get_in_the_box`, `get_release_history`, `get_reviews`, `get_price_history`, `get_detailed_facts`, `get_release_calendar`, `find_products`, `get_guide_summary`, `get_report_card`, `get_ownership_facts`, `get_best_for`, `get_variants_and_offers`, `get_company_profile`, `get_guide_extras` — the kept captured surface, 27 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `gadgetguide error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
