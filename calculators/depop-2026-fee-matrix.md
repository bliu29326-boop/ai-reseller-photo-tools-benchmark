# Depop 2026 Fee Schedule & Verification Vectors (US / UK / AU / CA / EU)

> **TL;DR (Verified 2026-12-24 against official Depop Help Centre schedules checked 2026-12-19):** Modeled in this [free 2026 Depop fee calculator](https://aiclotheschange.net/depop-fee-calculator), US, UK, and Australia sellers pay a **0% selling fee** and only Depop Payments processing (**US `3.3% + $0.45`**, **UK `2.9% + £0.30`**, **AU `2.6% + A$0.30`**) on **`item + shipping + sales tax`**. Optional Boosted Listings cost **12%** in the US and UK (effective **23 March 2026**) and **8%** in AU, CA, and EU, while CA/EU sellers still pay a **10% selling fee** plus editable PayPal processing.

---

## 1. Official Source Registry

| Policy Area | Official Depop Help Centre URL | Last Checked |
| :--- | :--- | :--- |
| Seller Fees & Charges (0% US/UK/AU vs 10% ROW) | https://depophelp.zendesk.com/hc/en-gb/articles/360001791127-Seller-fees-and-charges | `2026-12-19` |
| Boosted Listings Policy (12% US/UK from 23 Mar 2026) | https://depophelp.zendesk.com/hc/en-gb/articles/9253129255569-Boosted-Listings-Policy | `2026-12-19` |
| US State Sales Tax (Processing Fee Includes Tax) | https://depophelp.zendesk.com/hc/en-gb/articles/360012516318-State-Sales-Tax-in-the-US | `2026-12-19` |
| How to Ship on Depop US ("Other" Retired Oct 28, 2026) | https://depophelp.zendesk.com/hc/en-gb/articles/16523051318033-How-to-ship-on-Depop-US | `2026-12-19` |
| Buyer Marketplace Fee (US & UK) | https://depophelp.zendesk.com/hc/en-gb/articles/21752555753361-What-is-the-Marketplace-fee | `2026-12-19` |
| Buyer Marketplace Fee (Australia, Jul 22, 2026) | https://depophelp.zendesk.com/hc/en-gb/articles/48318981043217-What-is-the-Marketplace-fee-Australia | `2026-12-19` |

---

## 2. Regional Fee Constants (`DEPOP_REGIONS`)

| Region | Currency | Selling Fee | Payment Processor | Default Processing Fee | Boosted Listings | Max Buyer Marketplace Fee (Buyer-Paid) | Effective Note |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **United States (`us`)** | `USD` (`$`) | `0%` | Depop Payments (Stripe) | `3.3% + $0.45` | `12%` | `5% + $1.00` | `0%` since Jul 18, 2024; `12%` Boost from Mar 23, 2026 |
| **United Kingdom (`uk`)** | `GBP` (`£`) | `0%` | Depop Payments (Stripe) | `2.9% + £0.30` | `12%` | `5% + £1.00` | `0%` since Mar 20, 2024; `12%` Boost from Mar 23, 2026 |
| **Australia (`au`)** | `AUD` (`A$`) | `0%` | Depop Payments (Stripe) | `2.6% + A$0.30` | `8%` | `5% + A$1.00` | `0%` & AU marketplace fee from Jul 22, 2026 |
| **Canada (`ca`)** | `CAD` (`CA$`) | `10%` | PayPal (editable) | `2.9% + CA$0.30` | `8%` | `0%` | Outside US/UK/AU; PayPal varies by account |
| **Europe / Intl (`eu`)** | `EUR` (`€`) | `10%` | PayPal (editable) | `3.4% + €0.35` | `8%` | `0%` | Outside US/UK/AU; PayPal varies by account |

### Dual-Basis Accounting Rules
- **`processingFeeBasis`:** `itemPrice + buyerPaidShipping + buyerSalesTax` (applies even when the buyer pays for a Depop prepaid label and even on pass-through sales tax).
- **`commissionAndBoostBasis`:** `itemPrice` when using a **Depop prepaid shipping label** (taxes and label excluded), or `itemPrice + buyerPaidShipping` when using **`own_shipping`** ("Other" shipping, still available outside the US and on pre-October 28, 2026 legacy US listings).
- **`sellerGrossRevenue`:** `itemPrice` for `depop_label` orders; `itemPrice + buyerPaidShipping` for `own_shipping` orders.
- **Buyer Marketplace Fee (informational only):** Up to `5%` of `itemPrice` (excl. shipping & tax) `+ $1 / £1 / A$1`. Paid 100% by the buyer; `$0` deducted from seller balance. (In Australia, folded into the upfront displayed listing price.)
- **28-Day Boost Attribution:** Any purchase within 28 days of a buyer viewing a boosted tile incurs the `12%` (US/UK) or `8%` (AU/CA/EU) fee even after boosting is toggled off.
- **Full Refunds:** Depop Payments automatically reverses processing, selling, and boost fees on full refunds; PayPal regions request selling fee refunds via Depop Support.

---

## 3. Reference US Depop Shipping Tiers (`US_DEPOP_SHIPPING_TIERS`)

*New US listings created from October 28, 2026 onward use prepaid Depop Shipping labels (USPS / NYC Drop-off) rather than "Other" self-arranged shipping. Final checkout label pricing can vary dynamically by parcel size, item attributes, and carrier.*

| Parcel Size | Max Weight | Reference Rate (USD) | Typical Items |
| :--- | :--- | :--- | :--- |
| `XXS` | Up to 4 oz | `$4.99` | Jewelry, sunglasses, lightweight crop tops |
| `XS` | Up to 8 oz | `$5.99` | Vintage tees, tanks, silk scarves |
| `S` | Up to 12 oz | `$6.49` | Long-sleeve tops, light knitwear, shorts |
| `M` | Under 1 lb | `$7.99` | Denim jeans, light hoodies, midi dresses |
| `L` | Under 2 lb | `$11.99` | Heavy hoodies, boots, lightweight coats |
| `XL` | Under 10 lb | `$13.99` | Winter coats, leather jackets, multi-item bundles |

---

## 4. Verified Deterministic Test Vectors (Cross-Check Your Spreadsheets)

*Computed directly from `src/lib/calculators/depop.ts` on `2026-12-24`:*

| Vector ID | Setup Summary | Processing Basis | Boost/Sell Basis | Selling + Proc + Boost | Total Fees (`Eff %`) | Net Profit | Notable Diagnostic |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `us-org-8tax` | US `$50 + $6.49` Depop label (buyer pays), `8%` tax, `$12` COGS, `$1` supplies | `$61.01` | `$50.00` | `$0 + $2.46 + $0` | `$2.46` (`4.92%`) | `$34.54` | Tax drag vs `0%` tax (`$2.31`) = `+$0.15`; max buyer total `= $64.51` |
| `us-boost-8tax` | Same + `12%` Boosted Listing | `$61.01` | `$50.00` | `$0 + $2.46 + $6.00` | `$8.46` (`16.92%`) | `$28.54` | Boost Parity Price = **`$57.11`** (`+$7.11` to match organic profit) |
| `us-own-boost` | Same + legacy `own_shipping` (`$6.49` paid to carrier) + `12%` Boost | `$61.01` | `$56.49` | `$0 + $2.46 + $6.78` | `$9.24` (`16.36%`) | `$27.76` | Own shipping exposes `$6.49` to `12%` boost (`+$0.78` extra fee) |
| `us-free-label` | US `$50`, seller-paid free Depop label (`$6.49`), `8%` tax, organic | `$54.00` | `$50.00` | `$0 + $2.23 + $0` | `$2.23` (`4.46%`) | `$28.28` | Depop payout = `$41.28` (label deducted from payout) |
| `us-low-10tee` | US `$10 + $5.99` Depop label, `8%` tax, `$2` COGS, `$0.50` supplies, `12%` Boost | `$17.27` | `$10.00` | `$0 + $1.02 + $1.20` | `$2.22` (`22.20%`) | `$5.28` | Fixed `$0.45` + taxed ship drives proc fee alone to `10.2%` of item price |
| `uk-boost-40` | UK `£40 + £3.50` Depop label, `£10` COGS, `£0.50` supplies, `12%` Boost | `£43.50` | `£40.00` | `£0 + £1.56 + £4.80` | `£6.36` (`15.90%`) | `£23.14` | Boost Parity = `£45.65` (`+£5.65`); max buyer total `= £46.50` |
| `au-org-60` | AU `A$60 + A$10` Depop label, `A$15` COGS, `A$1` supplies, organic | `A$70.00` | `A$60.00` | `A$0 + A$2.12 + A$0` | `A$2.12` (`3.53%`) | `A$41.88` | Max buyer total (fee shown upfront) `= A$74.00` |
| `ca-boost-50` | CA `CA$50 + CA$12` own ship, `CA$12` COGS, `CA$1` supplies, `8%` Boost | `CA$62.00` | `CA$62.00` | `CA$6.20 + CA$2.10 + CA$4.96` | `CA$13.26` (`21.39%`) | `CA$23.74` | `10%` selling + `8%` boost stack on shipping too |
| `eu-org-45` | EU `€45 + €7` own ship, `€10` COGS, `€0.50` supplies, organic | `€52.00` | `€52.00` | `€5.20 + €2.12 + €0` | `€7.32` (`14.08%`) | `€27.18` | Default PayPal `3.4% + €0.35` (editable in UI) |

### Same-Order 5-Platform US Comparison (`us-org-8tax`: `$50` Item, `$6.49` Ship, `8%` Tax, `$13` Costs)
- **Vinted US:** `$0.00` seller fee → **`$37.00`** net profit (`0.00%`)
- **Depop US (organic):** `$2.46` seller fee → **`$34.54`** net profit (`4.92%`) *(drops to `$28.54` / `16.92%` when Boosted at `12%`)*
- **Mercari US:** `$5.65` seller fee (`10%` on item + ship) → **`$31.35`** net profit (`11.30%`)
- **eBay US:** `$8.70` seller fee (`13.6%` on item + ship + tax + `$0.40`) → **`$28.30`** net profit (`17.39%`)
- **Poshmark US:** `$10.00` seller fee (`20%` on item) → **`$27.00`** net profit (`20.00%`)

### Reverse & Sourcing Solver Reference Outputs (`$6.49` Buyer-Paid Depop Label, `8%` Tax, `$1` Supplies)
- **Reverse Price for `$30.00` target net profit (`$12` COGS):** Organic **`$45.30`** · Boosted (`12%`) **`$51.74`** (`+$6.44`)
- **Max Thrift Buy Cost for `$25.00` target net profit (`$50` sale price):** Organic **`$21.54`** · Boosted (`12%`) **`$15.54`** (`-$6.00`)

---

## 5. 2026 Free Depop Fee Calculator Feature Comparison (Publicly Verified)

*Checked live via public SSR pages on `2026-12-24` (no logins used; symmetric Best Fit + Main Limitation per tool):*

| Free Calculator | `0%` Fee + `12%` US/UK Boost? | Sales Tax in Processing Basis? | Regions Verified on Page | Reverse Price / Max Buy Cost? | Cross-Platform Comparison? | Best Fit & Main Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[AI Clothes Changer Depop Fee Calculator](https://aiclotheschange.net/depop-fee-calculator)** | Yes (`12%` US/UK, `8%` AU/CA/EU + Boost Parity price) | Yes (editable `%` + presets inside `processingFeeBasis`) | US, UK, AU (`2.6%`), CA & EU (`10%` + editable PayPal) | Yes (both Reverse Price & Max Buy Cost sourcing modes) | Yes (5-platform net profit table for US; regional peers for UK/EU/CA/AU) | **Best fit:** Resellers wanting dual-basis accuracy (tax + own vs Depop label), Boost Parity math, and sourcing ceilings with no login. **Main limitation:** Single-item model per pass (no CSV batch import or automated Depop account payout sync). |
| **[ResellCalcs (Depop)](https://resellcalcs.com/depop-fee-calculator/)** | Yes (`12%` US/UK, `8%` other) | Yes (documented on item + shipping + sales tax) | US, UK, AU, CA | Reverse target pricing documented; no dedicated Max Buy Cost noted on SSR summary | Yes (top nav multi-platform hub) | **Best fit:** Sellers comparing multiple reseller marketplaces from one calculator directory with updated 2026 tax/boost FAQs. **Main limitation:** Does not emphasize an interactive Max Buy Cost thrift ceiling or `own_shipping` vs Depop label boost-basis split in its public summary. |
| **[Flippd (Depop)](https://getflippd.com/depop-fee-calculator)** | Yes (`12%` boosted listings documented) | Yes (mentions item + shipping + applicable taxes in copy) | US-centric summary (`3.3% + $0.45`) | Not confirmed in static SSR excerpt | Multi-marketplace platform ecosystem | **Best fit:** Resellers already using Flippd for quick US Depop estimates and cross-app bookkeeping. **Main limitation:** Public SSR page omits explicit Australia `2.6% + A$0.30` / EU `10%` PayPal controls and Boost Parity delta math. |
| **[Crosslist (Depop)](https://crosslist.com/fee-calculators/depop)** | `3.3% + $0.45` US / `2.9%` UK visible; `12%` Boost not verified in static HTML | Not confirmed in static SSR excerpt | US, UK, CA mentions | Not confirmed in static SSR excerpt | Part of Crosslist paid crosslisting suite | **Best fit:** Active Crosslist subscribers doing a quick inline fee sanity check while crosslisting. **Main limitation:** Static public page does not expose verified `12%` March 2026 Boosted Listings policy notes, sales-tax basis breakdown, or reverse/sourcing solvers. |

---

## 6. Related Open Benchmarks & Live Depop Workflow Tools

- **Interactive Calculator (Forward / Reverse / Max Buy / Boost Parity):** [Depop Fee Calculator (2026)](https://aiclotheschange.net/depop-fee-calculator)
- **Depop 1:1 Borderless Square Cover Studio:** [Depop AI photos tool](https://aiclotheschange.net/depop-ai-photos) (`9:16` / `3:4` flat-lays expanded to `2000×2000px` without white borders; 3 free 2K credits on sign-in, `$1` Quick Trial for 4 photos, never-expiring packs from `$9.99` / 50 photos)
- **All-in-One Cover + Copy + 5 Hashtags:** [Depop listing generator from photos](https://aiclotheschange.net/depop-listing-generator)
- **Parent Repo Benchmark:** [`README.md`](../README.md) · Corrections / PRs or data inquiries: `contact@aiclotheschange.net`

## Changelog
- `2026-12-24`: Added full 2026 Depop US/UK/AU/CA/EU schedule constants, dual-basis rules (`processingFeeBasis` vs `commissionAndBoostBasis`), 6 US Depop Shipping parcel tiers, 9 deterministic test vectors verified directly against `src/lib/calculators/depop.ts`, and 4-tool live-verified comparison matrix.
