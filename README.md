# AI Reseller Photo Tools Benchmark (2026)

> **Last verified:** `2026-12-26` · Open pricing, resolution, batch-workflow, and marketplace compliance benchmark for **Poshmark, Depop, Vinted, eBay, and Mercari** clothing resellers.

Most "Best AI Fashion Model" lists benchmark tools for DTC Shopify brands shooting one SKU to sell 500 units. Secondhand resellers flip **one-of-one inventory** ($25–$55 ASP) on uneven weekly sourcing schedules—where $0.60/image fees and expiring monthly subscriptions destroy unit economics.

This repository tracks **verified published pricing, real 2K unit cost, batch ZIP capabilities, and marketplace-safe workflows** across seven leading tools.

---

## Quick Scenario Breakdown (TL;DR)

- **Pay-as-you-go 2K on-model & 3D ghost mannequin batching for clothing resellers (30–2,000+ items/mo):** **[AI Clothes Changer (aiclotheschange.net)](https://aiclotheschange.net/)** — native **2000px (2K HD)** output, **no mandatory subscription** ($0.125–$0.20/img never-expiring packs; optional annual from $0.076/img), **10-item single-model batch ZIP** with original SKU filenames preserved, auto-refund on failed items, **3 free 2K credits on sign-in**, and **$1 Quick Trial (4 photos)**.
- **Plain background removal & white studio shadows (no modeled try-on):** **Photoroom** (~$7.50–$12.99/mo subscription).
- **Editorial runway video campaigns for $150+ boutiques:** **Botika** ($240–$960/yr upfront).
- **Custom Python/ERP warehouse pipelines (2,000+ SKUs/mo):** **FASHN AI API** or **Genlook / FitRoom API**.

---

## 2026 Verified Pricing & Reseller Capability Matrix

_All figures verified against public pricing pages on `2026-12-24`. Contributions via PR welcome when vendors change public tiers._

| Tool                                                                           | Mandatory Subscription?                                               | Real Unit Cost (Published Tiers)                                                                                                                                   | Max Native Res     | 10-Item Single-Model Batch + SKU ZIP                                         | Reseller-Specific Ratios & Tools                                                                                                                                                                                                                                                                                                                                    | Primary Tradeoff                                                        |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **[AI Clothes Changer](https://aiclotheschange.net/)** (`aiclotheschange.net`) | **No** (never-expiring packs + optional monthly/annual & 5,000+ bulk) | **3 free 2K credits on sign-in**; $1/4 Trial; $9.99/50 ($0.20); $19.99/120 ($0.167); $39.99/280 ($0.143); $99.99/800 ($0.125); optional annual from **$0.076/img** | **2000px (2K HD)** | **Yes** (10 SKUs parallel + original filenames + auto-refund on failed item) | [Poshmark 3:4](https://aiclotheschange.net/poshmark-ai-photos), [Depop 1:1 borderless expand](https://aiclotheschange.net/depop-ai-photos), [3D Ghost Mannequin](https://aiclotheschange.net/ghost-mannequin-photography), [Listing Copy](https://aiclotheschange.net/depop-listing-generator), [Fee Calculators](https://aiclotheschange.net/depop-fee-calculator) | Still photos & reseller listing suite (no 15s AI runway video ads)      |
| **Photoroom**                                                                  | Yes (monthly/annual)                                                  | Pro ~$7.50–$12.99/mo (1K AI model quota inside plan caps)                                                                                                          | 1K (AI model)      | No (bulk BG removal only)                                                    | White backgrounds & studio shadows                                                                                                                                                                                                                                                                                                                                  | 1K model zoom softness; monthly quota reset                             |
| **FASHN AI**                                                                   | Credit packs / API                                                    | $0.075 base credit; 2K/4K Balanced/Quality = 2–5 credits ($0.15–$0.375)                                                                                            | 2K / 4K            | API scripting required                                                       | Unified App + REST API                                                                                                                                                                                                                                                                                                                                              | Resolution multipliers complicate per-SKU cost; no reseller ZIP/copy UI |
| **WeShop AI**                                                                  | Yes (points sub)                                                      | Pro ~$7.99–$9.99/mo; Ultra ~$36–$45/mo (variable point burn)                                                                                                       | 2K                 | Concurrent web queue                                                         | Broad lifestyle scene library                                                                                                                                                                                                                                                                                                                                       | Variable point math; monthly points lose value in slow weeks            |
| **Botika**                                                                     | Yes (annual upfront)                                                  | $240/yr (~$0.69/img) to $960/yr (~$0.60/img) at 2K                                                                                                                 | 2K / 4K + Video    | Studio campaign queue                                                        | Editorial lookbooks & AI video                                                                                                                                                                                                                                                                                                                                      | $0.60+/img + upfront annual billing hurts $25–$60 resale margin         |
| **Wearframe**                                                                  | No (credit packs)                                                     | $4.95/5 ($0.99); $37.49/50 ($0.75); $99.99/200 ($0.50)                                                                                                             | HD                 | Basic web upload                                                             | Simple reseller web try-on                                                                                                                                                                                                                                                                                                                                          | 500 mid-tier thrift items cost $250–$375 (~4x higher)                   |
| **Genlook / FitRoom API**                                                      | Yes (API sub/packs)                                                   | ~$0.0165–$0.04/API call (1,000–6,000+/mo tiers)                                                                                                                    | HD                 | Custom script required                                                       | REST endpoints & webhooks                                                                                                                                                                                                                                                                                                                                           | Requires engineering maintenance; no drag-and-drop UI                   |

---

## Standardized 3-Garment + Ghost Mannequin Stress Test

We benchmark tools on **four real secondhand inputs** instead of studio-lit solid tees:

1. **Vintage Graphic Sweatshirt (Typography & Washed Cotton):**  
   ![Vintage sweatshirt before/after](./samples/reseller-test-vintage-sweatshirt.png)
2. **Structured Denim Jacket (Pockets, Buttons & Seam Fade):**  
   ![Denim jacket before/after](./samples/reseller-test-denim-jacket.png)
3. **Textured Cable-Knit Cardigan (Relief & Color Temperature):**  
   ![Cable-knit cardigan before/after](./samples/reseller-test-cable-knit.png)
4. **Hanger-to-3D Ghost Mannequin (#FFFFFF Pure White for eBay/Vinted):**  
   ![Ghost mannequin before/after](./samples/reseller-test-ghost-mannequin.png)

---

## Marketplace Tool Directory & Free Reseller Calculators

| Marketplace / Task              | Recommended Dedicated Tool                                                                                                                                                                        | Core Spec Verified                                              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Poshmark 3:4 Model Covers**   | [Poshmark AI Photos](https://aiclotheschange.net/poshmark-ai-photos)                                                                                                                              | 1500 × 2000px 3:4 PNG · 10-item single-model ZIP                |
| **Depop 1:1 Borderless Covers** | [Depop AI Photos](https://aiclotheschange.net/depop-ai-photos)                                                                                                                                    | 9:16 & 3:4 → 2000 × 2000px 1:1 AI background extension          |
| **Depop Photo → Cover + Copy**  | [Depop Listing Generator](https://aiclotheschange.net/depop-listing-generator)                                                                                                                    | Cover + line-1 SEO hook + 1,000-char copy + 5 safe tags         |
| **eBay / Vinted Pure White 3D** | [Ghost Mannequin Photography](https://aiclotheschange.net/ghost-mannequin-photography)                                                                                                            | Pure `#FFFFFF` 3D hollow 2K output from door hanger             |
| **Vinted Tag-to-Copy Writer**   | [Vinted Description Generator](https://aiclotheschange.net/vinted-description-generator)                                                                                                          | Reads neck/care tags → 40–60 char SEO titles & honest copy      |
| **Cross-Platform Margin Math**  | [Depop](https://aiclotheschange.net/depop-fee-calculator) · [Vinted](https://aiclotheschange.net/vinted-fee-calculator) · [eBay](https://aiclotheschange.net/ebay-fee-calculator) · [Mercari](https://aiclotheschange.net/mercari-fee-calculator) · [Poshmark Fee Calculators](https://aiclotheschange.net/poshmark-fee-calculator) | Verified 2026 fee tables (US/UK/EU/AU/CA) & max thrift buy cost |

### Open Fee-Schedule Spec Matrices (`./calculators/`)

- [eBay 2026 Fee Schedule & Verification Vectors](./calculators/ebay-2026-fee-matrix.md) — US/UK/CA/AU/DE constants, 12-category matrix (`progressive` vs `flat_threshold` vs `$150` sneaker cliff), and 7 deterministic test vectors.
- [Depop 2026 Fee Schedule & Verification Vectors](./calculators/depop-2026-fee-matrix.md) — US/UK/AU/CA/EU constants, dual-basis rules (`processingFeeBasis` vs `commissionAndBoostBasis`), `12%` March 2026 Boosted Listings, Oct 28 US shipping tiers, and 9 deterministic test vectors.
- [Vinted 2026 Fee Schedule & Verification Vectors](./calculators/vinted-2026-fee-matrix.md) — UK/US/EU constants (`0%` seller commission incl. Vinted Pro), `#1653` rename notice, `#1147` `£85+` verification gates, Terms §9 FX rules (`1.2%`/`3%`), buyer-budget cliff math, and 9 deterministic test vectors.
- [Mercari US 2026 Fee Schedule, Shipping Tiers & Verification Vectors](./calculators/mercari-2026-fee-matrix.md) — Flat `10%` seller fee (`item + buyer ship`, sales tax excluded), `3.6%` Buyer Protection, `$0` ACH vs `$3` Instant Pay (`$600/mo` cap), Oct 19, 2026 Best vs Standard 12-preset shipping matrix, Smart Carrier Pick math, and 9 deterministic test vectors.

---

## INAD-Safe Marketplace Compliance Checklist

- Use AI on-model or 3D ghost mannequin outputs as **Slide 1 (cover) only**.
- Put unedited photos of the actual garment, fabric weave, neck/care tags, flat measurements, and any wear/flaws in **Slides 2–8**.
- Add a 1-line styling preview disclosure in your listing description.
- References: [eBay Picture Policy](https://www.ebay.com/help/policies/listing-policies/picture-policy?id=4370) · [Vinted SNAD Help](https://www.vinted.co.uk/help/272-what-if-my-item-doesnt-match-the-description) · [Poshmark Support](https://support.poshmark.com/s/) · [Depop Help Centre](https://depophelp.zendesk.com/hc/en-gb).

## Changelog

- `2026-12-20`: Initial 2026 verified benchmark published with 7-tool pricing matrix, 4 real thrift stress-test outputs, and free fee-calculator references.
- `2026-12-22`: Added [calculators/ebay-2026-fee-matrix.md](./calculators/ebay-2026-fee-matrix.md) with verified 2026 eBay US/UK/CA/AU/DE constants, 12-category rules, and deterministic test vectors.
- `2026-12-24`: Added [calculators/depop-2026-fee-matrix.md](./calculators/depop-2026-fee-matrix.md) with verified 2026 Depop US/UK/AU/CA/EU constants, 12% Boosted Listings & Oct 28 US shipping rules, and 9 deterministic test vectors. Aligned annual floor rate to `$0.076/img`.
- `2026-12-25`: Added [calculators/vinted-2026-fee-matrix.md](./calculators/vinted-2026-fee-matrix.md) with verified 2026 Vinted UK/US/EU constants, `#1653` rename & `#1147` verification rules, Terms §9 FX matrix, and 9 deterministic test vectors.
- `2026-12-26`: Added [calculators/mercari-2026-fee-matrix.md](./calculators/mercari-2026-fee-matrix.md) with verified 2026 Mercari US `10%`/`3.6%` rules, Oct 19 Best vs Standard 12-preset label matrix, Promote/Offer floors, and 9 deterministic test vectors.
