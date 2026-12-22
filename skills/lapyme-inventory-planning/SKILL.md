---
name: lapyme-inventory-planning
description: Analyze La Pyme stock pressure and decide whether to buy, transfer, wait, or investigate, then create a transfer or purchase order when the user requests execution. Do not use for a simple lookup of one known stock record.
---

# La Pyme Inventory Planning

Treat replenishment and purchase planning as one decision: identify stock pressure, understand demand under availability, and choose whether to buy, transfer, wait, or investigate.

Use `get_skill("inventory_rules")` and `get_skill("reporting")` when the request needs analytical stock or demand evidence.

## Build The Evidence

- Start from `list_inventory` with `belowMinimum: true`: the products below their minimum stock, most urgent first, with the same numbers as Reponer in the app. `suggested_order_quantity` already subtracts available, incoming, and draft purchase order units, and units in assembled kits: use it, do not calculate it again. 0 means that draft orders cover the need. Do not send `warehouse` with it: it adds up all warehouses.
- `minimum_stock_source` is `fixed` when the company typed the minimum and `automatic` when it comes from the last 30 days of sales. A product with fewer than 3 sales in 30 days and no fixed minimum is not in the list.
- Use `run_report` only for what that list does not answer: product-by-warehouse stock, transfer versus buy, another sales period, or products without a minimum. Also use it when `belowMinimum` is refused because the member cannot see purchase orders or every warehouse, and say so.
- Use `list_inventory` with one `warehouse` for a narrowed current operational lookup or to confirm a specific execution target. For known products, send all their IDs in `ids` or SKUs in `skus` (up to 100 per call) in one call per warehouse. Never call `list_inventory` once per product. Do not request an unbounded product-by-warehouse matrix.
- Use `list_purchases` only to enrich a shortlist with recent supplier, cost, voucher, or balance context. Purchase history is not the primary demand signal.
- For a report, if the user did not supply a horizon, choose a sensible recent evidence period, commonly 90 days, and state the assumption.

Rank candidates by stock pressure and credible demand, not raw rotation alone. Consider available, reserved, and incoming stock. `inventoryUnitsSoldPerDay` is units sold divided by the calendar days of the period, not by days in stock. `daysOutOfStock` also counts days before a product's stock history, so a high value can mean missing history or a catalog change, not a confirmed stockout. Do not infer lost demand or divide period sales by `daysInStock` because `daysOutOfStock` is high. Adjust for a stockout only with reliable stock history and matching sales for the same item over the same observed days; otherwise state the limitation and keep the calendar-day rate.

Compare warehouses before recommending a purchase. If the organization has enough available stock in another location, recommend a transfer. Recommend buying the `suggested_order_quantity` of products below their minimum. For other products, recommend buying only when organization-level available plus incoming stock cannot cover the horizon and the demand signal is credible. Recommend waiting when stock or incoming supply covers the horizon. Recommend investigation when supplier, cost, movement, or availability evidence is contradictory or incomplete.

## Execute Only The Chosen Action

- Use `save_transfer` after the user requests the transfer and the source, destination, products, and quantities are resolved.
- Confirm source availability before calling `save_transfer`; the tool can create a transfer from an already negative source balance.
- Use `save_purchase_order` after the user requests the purchase order and the supplier, destination warehouse, products, quantities, and expected costs are resolved.
- An exact execution request is sufficient authorization. Do not turn analysis or a recommendation into a write.
- Product report rows can represent a product with multiple variants. If a write returns variant candidates, select the user's intended variant or ask them; do not guess.

Return a compact ranked recommendation with the product, proposed action, current stock picture, demand signal, urgency, and missing evidence. After a write, report the created transfer or purchase order and any unresolved or skipped items.
