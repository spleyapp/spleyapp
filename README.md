# Spley Ventures — Deterministic AI-Era Security, DeFi, Compliance & 3D Tooling

We build **zero-fluff, deterministic diagnostic tools, open-source MCP servers & CLIs, hardened infrastructure stacks, and 60fps 3D/WebAudio developer assets** — all 100% read-only where auditing wallets/configs, with instant **x402 Base Mainnet USDC** machine-payable APIs and non-custodial crypto / commercial kit unlocks.

> **Direct Contact & Custom 24–48h Engineering Sprints:** [or@spley.app](mailto:or@spley.app)

---

## Live Production Tools & Interactive Studios

| Product | Category | What It Solves Right Now (Dec 2026) | Machine API (`x402` Base USDC) |
| :--- | :--- | :--- | :--- |
| **[VaultSentinel](https://vaultsentinel.netlify.app)** | DeFi Vault Risk | Live 100% read-only Morpho, Kamino & Euler exit-liquidity, bad-debt shock & EIP-1967 curator governance radar (`134+` vaults / `$3.8B+` TVL) | `GET /api/x402/vault-score` (`$0.02`)<br>`GET /api/x402/wallet-xray` (`$0.05`) |
| **[OracleGuard](https://oracleguard.netlify.app)** | Prediction Markets | 100% read-only Polymarket, Limitless & Kalshi resolution-clause X-Ray, UMA dispute history & cross-venue fake-arb scanner (`150+` live markets) | `GET /api/x402/market-risk` (`$0.03`)<br>`GET /api/x402/wallet-hazard` (`$0.05`) |
| **[PolyTax8949](https://polytax8949.netlify.app)** | Crypto Tax & 1099-DA | Read-only Polymarket Data API v2 Form 8949 & Dec 31 tax-loss harvest scanner catching dangling `$0` expired losing shares & FIFO/HIFO savings | `GET /api/x402/tax-audit` (`$0.05`) |
| **[MoRSwitch](https://morswitch.netlify.app)** | SaaS Billing Cutoff | **Lemon Squeezy Mar 31, 2027 Shutdown** 197-country Stripe Managed eligibility checker, Year-1/Year-2 fee calculator, client-side PayPal MRR CSV scan & Migration Kit | `GET /api/x402/mor-quote` (`$0.01`) |
| **[ShopCliff](https://shopcliff.netlify.app)** | Shopify 2027 Cutoff | **Shopify Dec 8 `allowed_sources` & Jan 1 Expiring Offline Token** compliance auditor, Webhook 401 Storm simulator & Redis/Postgres refresh-lock kit | `POST /api/x402/audit-toml` (`$0.02`) |
| **[StackBay](https://stackbay.netlify.app)** | AI & n8n DevOps | Post-Black-October zero-plaintext-key hardened n8n (`CVE-2026-21858` patched) & 24/7 OpenClaw stacks, TCO router & browser `workflow.json` cost-bomb scanner | `POST /api/x402/scan-workflow` (`$0.02`) |
| **[ShaderDrop](https://shaderdrop-studio.netlify.app)** | 3D / WebGL / Game VFX | 60fps live WebGL2 shader customizer exporting parameterized Three.js / R3F, Godot 4 `.gdshader`, Unity URP `.shader` & Shopify `.liquid` | `GET /api/x402/shader-pack` (`$2.00`) |
| **[SynthJuice](https://synthjuice.netlify.app)** | Game Audio & Godot 4 | 100% pure WebAudio DSP procedural 16-bit WAV Game SFX Studio (zero AI-tag risk!) + Godot 4 Free Console Porting Kit (PS5/Xbox/Switch glyphs & TRC SaveGuard) | `GET /api/x402/sfx-recipe` (`$0.05`) |
| **[SB122Ready](https://sb122ready.netlify.app)** | CA SB 122 Tax Cutoff | **California SB 122 (Jan 1, 2027)** `$500k` nexus calculator, Taxable SaaS/AI vs Exempt IaaS/Games SKU split & Stripe `txcd_*` compliance kit | `POST /api/x402/sb122-check` (`$0.02`) |

---

## Zero-Auth Open-Source CLIs, MCP Servers & 1-Click Templates

Run directly with zero setup via `npx` — built for **Claude Code, Cursor, OpenClaw, n8n, Three.js, Godot 4 & autonomous agents**:

```bash
# DeFi Vault Exit-Liquidity & Trap Radar MCP Server (Morpho + Kamino)
npx -y github:spleyapp/vault-sentinel-mcp

# Prediction Market Resolution-Trap & UMA Dispute Auditor MCP Server
npx -y github:spleyapp/oracle-guard-mcp

# Lemon Squeezy Shutdown CSV PayPal-Churn & 37-Country Eligibility CLI
npx -y github:spleyapp/ls-migrate-check --demo

# Shopify Dec 8 allowed_sources & Jan 1 Expiring Offline Token CLI Auditor
npx -y github:spleyapp/shopcliff-check --demo
```

### Featured Open-Source Repositories
- **[spleyapp/vault-sentinel-mcp](https://github.com/spleyapp/vault-sentinel-mcp)** — Live Morpho/Kamino exit-liquidity & EIP-1967 proxy governance MCP server + CLI
- **[spleyapp/oracle-guard-mcp](https://github.com/spleyapp/oracle-guard-mcp)** — Zero-dependency Polymarket/Limitless UMA resolution-trap MCP server + CLI
- **[spleyapp/ls-migrate-check](https://github.com/spleyapp/ls-migrate-check)** — Client-side Lemon Squeezy shutdown MRR & PayPal churn risk analyzer CLI
- **[spleyapp/shopcliff-check](https://github.com/spleyapp/shopcliff-check)** — Shopify Dec 8 `allowed_sources` & Jan 1 expiring offline token static CLI scanner
- **[spleyapp/shaderdrop-free](https://github.com/spleyapp/shaderdrop-free)** — Free MIT 60fps Three.js / Godot 4 / Unity URP shaders (*Liquid Iridescent Silk* & *Volumetric Aurora*)
- **[spleyapp/godot-console-glyphs-free](https://github.com/spleyapp/godot-console-glyphs-free)** — Free MIT Godot 4 PS5 / Xbox / Switch controller glyph starter pack
- **[spleyapp/n8n-hardened-railway](https://github.com/spleyapp/n8n-hardened-railway)** — CVE-2026-21858 patched `n8nio/n8n:2.1.4` 1-click Railway template w/ entropy gate & RCE node lock
- **[spleyapp/agent-costguard-railway](https://github.com/spleyapp/agent-costguard-railway)** — Zero-dependency Node 22 LLM reverse proxy w/ hard daily USD kill-switch & `max_tokens` clamp

---

## Autonomous Agent Discovery (`x402` v2 + `llms.txt`)

Every live endpoint above implements **HTTP `402 Payment Required` (`x402` v2)** settling **Base Mainnet USDC** (`eip155:8453`) via the zero-auth **PayAI Facilitator** (`https://facilitator.payai.network`), and publishes machine-readable discovery at `/.well-known/x402`, `/.well-known/agent-card.json`, and `/llms.txt`.

- **Security & Trust Posture:** All wallet/DeFi/tax/prediction scanners are **100% read-only** — we never ask users to connect a wallet or sign messages just to scan.
- **B2B Partnerships, Featured Slots & 24h Custom Engineering Sprints:** [or@spley.app](mailto:or@spley.app)
