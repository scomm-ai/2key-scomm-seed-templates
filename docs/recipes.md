# Change the shop (Scomm)

This is **your** [`catalog.json`](../catalog.json). Edit it, open a pull request. Your billing contact will help. You do not run apply — we apply when this fork triggers the **Scomm VM**.

Shop card **titles** are each plan's `displayName`. Plans are keyed by **plan code**; search the file for the code.

## Your plans

| Shop title | Plan code | Offerings (code × units) | Price / year |
|------------|-----------|--------------------------|--------------|
| Scomm Desktop | `desktop` | `desktop` ×1 | US$10 (required for every other add-on) |
| AI-Assistant | `ai_assistant` | `ai_assistant` ×1 | US$10 |
| Post-Quantum E2EE | `pqc` | `pqc` ×1 | US$15 |
| Custom Colours & Backgrounds | `accent_color` | `accent_color` ×1 | US$5 |
| Basic Bundle | `basic_bundle` | `desktop`, `ai_assistant`, `pqc`, `accent_color` ×1 each | US$25 |
| Campaign-Manager | `campaign_manager` | `campaign_manager` ×1 | US$15 (desktop only; not in the Basic Bundle) |

Hidden (`"isActive": false`, kept so existing subscriptions keep their names): `local_ai` (Local-AI); `outlook_pgp_pqc` (Outlook OpenPGP ECC+PQC).

Removed: Linux is not sold separately — Scomm Desktop covers Windows, macOS and Linux (`linux`, `scomm_linux`, `linux_version` are gone). Outlook OpenPGP ECC is free, so `pgp` and `outlook_pgp_ecc` are gone, and with them the old `all_addons_bundle`. Apply never deletes rows, so subscriptions that already hold these codes keep them.

Product code: `scomm` (shown as "Scomm.AI"). App host: `scommDesktop` (Windows, macOS, Linux) with `licensedPlatforms: ["desktop"]`: phones and tablets cannot register a license device. Surface: `scomm`. The base offering `desktop` covers up to 3 devices (`maxDevices: 3`); add-ons have no device allowance of their own. Every add-on `requiresOfferings: ["desktop"]`. Scomm grants no numeric resources today (`resources: {}`). Trial is 30 days on every plan. Campaign-Manager emails sent on the trial carry a small "Sent by Scomm.AI" line; with a paid license it is off unless the user turns it on.

IDR is a **separate tenant** (own seed repo, own billing VM, own DB). Do not add IDR packages to this file.

## Change a price

Find the plan by its code, then edit `basePrice`. Leave the plan code and `"annual"` / `"monthly"` keys alone.

```json
"ai_assistant": {
  "displayName": "AI-Assistant",
  "offerings": { "ai_assistant": 1 },
  "pricings": {
    "annual": { "currency": "USD", "basePrice": 10 }
  }
}
```

Change `10` to the new amount. Keep `"USD"`.

## Change the text customers see

- Shop card title → `displayName` on that **plan**
- Plan blurb → `description` on that **plan**
- Add-on label in apps → `displayName` on that **offering** (under `offerings`, not `plans`)

Do not change the **code** (the quoted key).

## Change the portal's look

`theme` in [`storefront.json`](../storefront.json) sets the billing portal's colours, fonts and corners:

- `colors.light` / `colors.dark` — `#rrggbb` per token. `primary` is buttons and links, `sidebar*` the left menu, `backdrop-from` / `backdrop-to` the sign-in page gradient and `backdrop-foreground` the text on it. Tokens you leave out keep the portal default. The full list is in `schemas/storefront.schema.json` (`themePalette`).
- `fonts.body` / `fonts.heading` — a [Google Fonts](https://fonts.google.com) family name, e.g. `"Inter"`.
- `radius` — corner rounding in rem, `0` (square) to `1.5`.
- `appearance` — `"light"`, `"dark"` or `"system"`: what viewers see until they pick with the portal's sun/moon button.

`npm run validate`, then open a PR. Customers see it after the next apply.

## Stop selling

On the plan (or offering) set `"isActive": false`. Do **not** delete the code. If anyone still subscribes, apply will fail.

## Add an add-on or app

You add the codes. Your billing contact will sit with you.

1. Put the offering under `products.scomm.offerings` with `settings.surfaces` that match a host and `settings.requiresOfferings: ["desktop"]` for an add-on.
2. Put a plan under `products.scomm.plans` with a new plan code, a `displayName`, and `offerings: { "<offering code>": 1 }` (several codes for a bundle; a number above 1 puts several units in the plan).
3. `npm ci && npm run validate` — commit `hosts.json` if it changed.
4. Open a PR.

Field list: [catalog.md](catalog.md). Do not copy [examples/sample-shop/](../examples/sample-shop/) over the live root.

## First-login emails

Root [`auth.json`](auth.md) is yours to change (no passwords). You open the PR.

## Hard rules

| Do not | Why |
|--------|-----|
| Rename a live code | New SKU, not a rename. Add a new code; hide the old one. |
| Delete a code people still pay for | Apply fails. Use `"isActive": false`. |
| Hand-edit `hosts.json` / `schemas/` | Validate writes hosts; we ship schemas. |

A green PR is not in the shop until we apply on the Scomm VM.
