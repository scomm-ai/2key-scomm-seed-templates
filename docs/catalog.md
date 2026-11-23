# `catalog.json`

Day-to-day changes (price, description, hide a SKU): **[recipes.md](recipes.md)**. This page is the field list.

Do not put database ids in this file. We assign those when we apply.

Keep `"$schema": "./schemas/catalog.schema.json"` at the top.

**Scomm live data is root `catalog.json`.** Product code `scomm` (shown as "Scomm.AI"). Surface `scomm` (`office` only for the retired Outlook offering). Host `scommDesktop` (Windows, macOS, Linux; licenses desktop devices only). `examples/` is not the shop. IDR is a **different tenant** with its own seed repo — never merge IDR SKUs into this root file.

## Example shape

```json
{
  "$schema": "./schemas/catalog.schema.json",
  "schemaVersion": 1,
  "surfaces": ["web", "desktop"],
  "platforms": ["linux"],
  "hosts": {
    "web": { "surfaces": ["web"] },
    "desktop": {
      "surfaces": ["desktop"],
      "excludePlatforms": ["linux"],
      "licensedPlatforms": ["desktop"]
    }
  },
  "products": {
    "example": {
      "displayName": "Example",
      "description": "What this product is",
      "isActive": true,
      "resources": {
        "disk_space_gb": { "displayName": "Disk space", "unit": "GB" }
      },
      "offerings": {
        "basic": {
          "displayName": "Basic",
          "settings": { "surfaces": ["web", "desktop"], "maxDevices": 3 }
        },
        "storage": {
          "displayName": "Storage 10 GB",
          "resources": { "disk_space_gb": 10 },
          "settings": { "surfaces": ["web", "desktop"], "requiresOfferings": ["basic"] }
        }
      },
      "plans": {
        "basic": {
          "displayName": "Basic",
          "trialDays": 30,
          "offerings": { "basic": 1 },
          "pricings": { "annual": { "currency": "USD", "basePrice": 10 } }
        },
        "storage": {
          "displayName": "Storage 10 GB",
          "offerings": { "storage": 1 },
          "pricings": { "annual": { "currency": "USD", "basePrice": 5 } }
        },
        "pro_bundle": {
          "displayName": "Pro Bundle",
          "offerings": { "basic": 1, "storage": 2 },
          "pricings": { "annual": { "currency": "USD", "basePrice": 25 } }
        }
      }
    }
  }
}
```

You choose the words (`web`, `desktop`, host names, codes). Scomm’s live keys are in the root file, not this skeleton.

## What each part is

| You fill | Meaning |
|----------|---------|
| `surfaces` | Labels for “which kind of app” (email vs office, web vs desktop, …). List them here before you use them on an offering. |
| `platforms` | Extra OS labels for offerings (today: `linux` if you have a Linux-only SKU). |
| `hosts` | Your apps. Each host lists which `surfaces` it sells. Optional `excludePlatforms` hides Linux-only SKUs from a desktop host. Optional `licensedPlatforms` lists the **device** platforms the app licenses (`desktop`, `web`, `ios`, `android`); a device of another platform cannot be registered for it. Leave it out to license every platform. |
| `products` | Keyed by **product code** (e.g. `scomm`). `displayName` is what people see. |
| `resources` | Countable amounts a product grants (disk space, mailboxes): `{ "displayName", "unit" }` per resource key. Scomm has none today (`{}`). |
| `offerings` | **What the app unlocks.** Keyed by **offering code**: the one code apps and licenses use. No price. |
| `plans` | **What the shop sells.** Keyed by **plan code**. `offerings` maps offering codes (on that product) to how many units one plan contains: one offering sold alone, or several for a bundle. A plan lists at least one offering. Plan codes are unique in the whole file. |
| `pricings` | `annual` / `monthly` / `quarterly` → `{ "currency": "USD", "basePrice": 10 }`. One currency per interval. |

Codes use letters, digits, `_`, `.` and `-` (no spaces). Optional `billingEngineTag` is a note for us. `schemaVersion` is `1`.

## Offering fields

| Field | Meaning |
|-------|---------|
| `displayName` | Label in apps and the shop. |
| `isActive` | `false` hides it (keep the key while anyone holds it). |
| `resources` | Optional: resource key → amount **one unit** of this offering grants (above 0). Only resources of the same product. |
| `settings.surfaces` | Which of your surfaces this offering belongs to (required). |
| `settings.platforms` | Optional OS scope. |
| `settings.maxDevices` | Devices a member may register with this offering. Put it on base offerings only (Scomm: `desktop`, `linux`); add-ons need none. |
| `settings.requiresOfferings` | Offerings the same person must also hold, seat for seat (Scomm add-ons require `desktop`). |
| `settings.satisfiesOfferings` | Offerings this one also counts as (Scomm's retired `linux` counts as `desktop`). |
| `settings.usageGrants` | Optional prepaid usage, e.g. `{ "my.meter": { "quantity": 1000 } }`. |
| other `settings` keys | Your own values (text or flags). Apps read them from the catalog export; they never go in the license. |

## Plan fields

| Field | Meaning |
|-------|---------|
| `displayName` | Shop card title. |
| `description` | Shop card text. |
| `trialDays` | Free days before the first charge (leave out for none). |
| `isActive` | `false`: not sold (kept for existing subscriptions). |
| `comingSoon` | `true` with `isActive: false`: shown as "Coming soon" without a price. |
| `offerings` | Offering code → units in one plan (1 or more). |
| `pricings` | Prices by billing interval. |

Billing works out from `offerings` whether a plan is a **bundle** (more than one offering), a **base** plan (an offering that requires nothing; its subscription is a Seat) or an **add-on** (every offering requires something). You do not write these.

## What a license grants

A license lists each subscription with its plan code and, already multiplied by the quantity bought, the offering units and resource amounts it grants (e.g. Pro Bundle × 2 → `{ "basic": 2, "storage": 4 }`, `{ "disk_space_gb": 40 }`). Apps add these up over subscriptions that have not ended.

`npm run validate` checks the file shape. Billing checks the rest when we apply: unknown or repeated codes, plans without offerings, units below 1, amounts of 0, a resource of another product, a requirement naming an unknown offering, currencies.

## Hosts and `hosts.json`

You name hosts. You do **not** list offering codes by hand.

`npm run validate` writes `hosts.json` (product codes, each host's offering codes and `licensedPlatforms`; **no prices**). Commit it. Do not edit it by hand.

An offering appears on a host when:

1. It shares a surface with that host, and
2. It is not limited to platforms the host excludes (typical: Linux-only SKU skipped on desktop).

Apps that need names, settings, resources and prices bundle the **catalog export** billing writes from this file (`npm run billing-seed -- export --dir <this repo> --out …` in the billing repo; format in billing's `docs/catalog-export.md`).

## Changing a live catalog

Day-to-day: [recipes.md](recipes.md). Summary:

| You want to | Do this |
|-------------|---------|
| Change price or copy | Edit `basePrice` / `description` / `displayName`. Leave the **code** alone. |
| Stop selling | `"isActive": false`. |
| New add-on or app | You add the codes (billing contact helps). Validate and commit `hosts.json`. PR. |
| Remove a SKU people still pay for | **Do not delete the code.** Hide it instead. |

Renaming a **code** is a new SKU, not a rename. Add a new code; hide the old one.

When the catalog **format** changes, we update `schemas/` in this repo. Pull that; do not edit schema files yourself.
