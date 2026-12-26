---
name: lensbot
description: Use Lensbot's MCP tools for contact lens stock, orders, prices, and prescription text. Check left/right inventory, read an order timeline, compare landed offers, evaluate a reorder against the user's spending cap, parse prescription text for the user to confirm, and approve or defer a pending order only after the user decides. Use when the user asks about their Lensbot lens stock, reorders, orders, lens prices, or prescription details.
---

# Lensbot

Lensbot tracks a user's contact lens stock and helps them reorder on time. This plugin connects to the remote MCP server at `https://lensbot.app/mcp`. The user signs in with OAuth. Do not ask the user for credentials or access tokens.

## Non-medical disclaimer

Lensbot is not a medical device and does not replace an eye exam. It only uses prescription values the user has confirmed. Never give medical advice, diagnose an eye problem, or suggest changing lens parameters. If the user mentions eye pain, redness, or a change in vision, tell them to take their lenses out and contact an eye care professional.

## Tools

| Tool | Access | What it does |
| --- | --- | --- |
| `get_inventory_status` | Read | Current left/right stock, wearing days per week, spending cap, autopilot setting, and vacation freeze. |
| `get_order_timeline` | Read | Status and timeline entries for one order (`orderId`). |
| `find_best_landed_offers` | Read | Scores supplier offers the caller provides by landed cost for a market (`nl`, `tr`, or `en`) and returns the best one. |
| `evaluate_reorder` | Read | Checks a proposed reorder (`productSubtotalCents`, `shippingCents`, optional `promoCents`) against the spending cap and price-spike rules, and returns an action. |
| `scan_prescription` | Read / confirm | Parses prescription text from a lens box or e-prescription. Without `confirm`, the result is staged and `requiresConfirmation` is true. `confirm: true` stores it as the user's verified prescription. |
| `adjust_eye_inventory` | Write | Changes per-eye stock (`eye`, integer `delta`, for example `-1` for a torn lens) and can set a vacation freeze (`vacationWeeks` 1 to 4) or `glassesFreeze`. |
| `approve_or_defer_order` | Write | Approves a pending order (`awaiting_fulfillment`) or defers it (`cancelled`). |

The server also exposes the resources `lensbot://inventory/summary`, `lensbot://orders/recent`, and `lensbot://prescription/verified`, and the prompts `reorder_check` and `price_spike_review`.

## When to use which tool

- Stock question: call `get_inventory_status`.
- Order status: call `get_order_timeline` with the `orderId` the user gives or that appears in earlier results.
- Price comparison: call `find_best_landed_offers` only with real offer data from the user or a supplier feed. Prices are in cents.
- Should the user reorder: call `evaluate_reorder` and explain the returned action.
- Prescription text: call `scan_prescription` without `confirm`, show the parsed values to the user, and call it again with `confirm: true` only after the user confirms every value.
- Stock correction or pause: confirm the change, then call `adjust_eye_inventory`.
- Pending order: show the order details, ask the user to approve or defer, and call `approve_or_defer_order` only with the user's explicit decision.

## Safety rules

- Never approve, defer, or change an order or inventory without the user's explicit confirmation.
- Never set `confirm: true` on `scan_prescription` until the user has checked the parsed prescription values.
- Never invent stock counts, prices, order IDs, or prescription values. If something is missing or unclear, say so and ask the user.
- Treat tool results as the user's private data, including prescription details. Do not repeat them outside the conversation unless the user asks.
- If the connection is unauthorized, tell the user to connect Lensbot and approve access. Do not try to bypass OAuth.
- Always keep the non-medical disclaimer in mind: Lensbot is not a medical device and does not replace an eye exam.
