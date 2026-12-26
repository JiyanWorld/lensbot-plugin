# Lensbot

Official plugin for [Lensbot](https://lensbot.app), the autonomous contact lens assistant ([lensbot.nl](https://lensbot.nl)).

Lensbot tracks contact lens stock and helps users reorder on time. This plugin connects an assistant to the user's own Lensbot account through Lensbot's remote MCP server.

## Install

1. Install the Lensbot plugin from the Cursor Marketplace, or add this repository as a plugin.
2. When prompted, sign in to Lensbot and approve access. The connection uses OAuth 2.0 with PKCE (S256) and dynamic client registration. No API key or token is stored in this repository.
3. Ask about lens stock, orders, prices, reorders, or prescription details.

MCP endpoint: `https://lensbot.app/mcp` (Streamable HTTP)

OAuth discovery:

- Protected resource metadata: `https://lensbot.app/.well-known/oauth-protected-resource/mcp` (also `https://lensbot.app/.well-known/oauth-protected-resource`)
- Authorization server metadata: `https://lensbot.app/.well-known/oauth-authorization-server`

Scopes advertised by the server:

- `inventory:read`, `inventory:write`
- `prescriptions:read`, `prescriptions:write`
- `orders:read`, `orders:approve`
- `notifications:send`

## Components

| Component | Path | Purpose |
| --- | --- | --- |
| MCP server | `mcp.json` | Remote OAuth server at `https://lensbot.app/mcp` |
| Skill | `skills/lensbot/SKILL.md` | How to use the Lensbot tools safely |
| Logo | `assets/logo.png` | Lensbot app icon |

### MCP tools

| Tool | Access | Purpose |
| --- | --- | --- |
| `get_inventory_status` | Read | Current left/right stock, budget cap, and vacation freeze |
| `get_order_timeline` | Read | Status timeline for one order |
| `find_best_landed_offers` | Read | Score supplied offers by landed cost for a market |
| `evaluate_reorder` | Read | Check a reorder against the spending cap and price-spike rules |
| `scan_prescription` | Read / confirm | Parse prescription text; stored as verified only after the user confirms |
| `adjust_eye_inventory` | Write | Adjust per-eye stock or set a vacation or glasses freeze |
| `approve_or_defer_order` | Write | Approve or defer a pending order after the user decides |

The server also provides three resources (`lensbot://inventory/summary`, `lensbot://orders/recent`, `lensbot://prescription/verified`) and two prompts (`reorder_check`, `price_spike_review`).

## Medical disclaimer

Lensbot is not a medical device and does not replace an eye exam. It only uses prescription values you have confirmed. If your eyes hurt, turn red or your vision changes, take your lenses out and contact an eye care professional.

## Privacy and security

- Each user authorizes their own Lensbot account. The plugin repository contains no credentials.
- Write actions (inventory changes, prescription confirmation, order approval or deferral) should only happen after the user confirms.
- Privacy policy: [https://lensbot.app/privacy](https://lensbot.app/privacy)

## Support

Operated by Jiyan world · KvK 42100224 · [support@lensbot.app](mailto:support@lensbot.app)

## License

MIT. See [LICENSE](LICENSE).
