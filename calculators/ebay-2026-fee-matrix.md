# eBay 2026 Fee Schedule & Verification Vectors (US / UK / CA / AU / DE)

> **TL;DR (Verified 2026-12-22 against official eBay schedules checked 2026-12-18):** Modeled in this [free 2026 eBay fee calculator](https://aiclotheschange.net/ebay-fee-calculator), most US eBay non-store orders charge **13.6% up to $7,500 (2.35% above) + $0.30 (≤$10) or $0.40 (>$10)** on the full buyer checkout total (`item + shipping + sales tax`). UK private sellers pay **0%** standard Final Value Fee (buyer pays protection fee); UK business sellers pay **11.9% (Clothing) / 12.9% (Most) + 0.35% Regulatory Operating Fee + £0.30/£0.40**.

---

## 1. Official Source Registry

| Region / Track | Official eBay Help URL | Last Checked |
| :--- | :--- | :--- |
| US Non-Store Selling Fees | https://www.ebay.com/help/selling/fees-credits-invoices/selling-fees?id=4822 | `2026-12-18` |
| US Store Subscriber Fees | https://www.ebay.com/help/selling/fees-credits-invoices/store-selling-fees?id=4809 | `2026-12-18` |
| UK Business Seller Fees | https://www.ebay.co.uk/help/selling/fees-credits-invoices/fees-business-sellers?id=4809 | `2026-12-18` |
| UK Private Seller Fees | https://www.ebay.co.uk/help/selling/fees-credits-invoices/fees-private-sellers?id=4822 | `2026-12-18` |

---

## 2. Marketplace Constants (`EBAY_MARKETPLACES`)

| Marketplace | Currency | Fixed Fee (≤ Threshold) | Fixed Fee (> Threshold) | Threshold | International Fee | Regulatory Operating Fee (ROF) | Basic Store Monthly (Annual Benchmark) | Private 0% Mode? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **eBay US** (`eBay.com`) | `USD` (`$`) | `$0.30` | `$0.40` | `$10` | `1.65%` | `0.00%` | `$21.95` | No |
| **eBay UK** (`eBay.co.uk`) | `GBP` (`£`) | `£0.30` | `£0.40` | `£10` | `1.65%` | `0.35%` | `£27.00` | Yes |
| **eBay Canada** (`eBay.ca`) | `CAD` (`CA$`) | `CA$0.30` | `CA$0.40` | `CA$10` | `1.65%` | `0.00%` | `CA$21.95` | No |
| **eBay Australia** (`eBay.com.au`) | `AUD` (`A$`) | `A$0.30` | `A$0.40` | `A$10` | `1.65%` | `0.00%` | `A$24.95` | No |
| **eBay Germany** (`eBay.de`) | `EUR` (`€`) | `€0.35` | `€0.35` | `€10` | `1.65%` | `0.35%` | `€39.95` | Yes |

### Account-Level Modifiers
- **Fee Basis:** `grossRevenue + buyerSalesTax`, where `grossRevenue = soldPrice + shippingCharged` and `buyerSalesTax = grossRevenue × salesTaxPct`.
- **Top Rated Plus:** `-10%` applied to the **variable FVF portion only** (does not discount per-order fixed fee, promoted ad fee, international fee, or ROF).
- **Below Standard:** `+6%` surcharge on the full `feeBasis`.
- **Promoted Listings Standard:** `feeBasis × promotedAdRatePct` (when `grossRevenue > 0`).
- **UK Private Buyer Protection Estimate (paid by buyer, reference only):** `£0.75 + min(itemPrice, £300) × 4% + max(0, itemPrice - £300) × 2%`.

---

## 3. Complete 12-Category Fee Schedule (`EBAY_CATEGORY_RULES`)

*Mode definitions: `progressive` taxes each slice at its bracket rate; `flat_threshold` applies one flat rate to the entire `feeBasis` based on which threshold the total falls into.*

| Category ID | Mode | US Non-Store / Starter | US Basic / Premium / Anchor Store | Special Override / UK Business Tier |
| :--- | :--- | :--- | :--- | :--- |
| `most_categories` | `progressive` | `13.6%` ≤ `$7,500`; `2.35%` above | `12.7%` ≤ `$2,500`; `2.35%` above | UK Business: `12.9%` |
| `clothing_shoes` | `progressive` | `13.6%` ≤ `$7,500`; `2.35%` above | `12.7%` ≤ `$2,500`; `2.35%` above | UK Business: `11.9%` |
| `athletic_shoes` | `progressive` + override | `13.6%` under `$150`; **`8%` + `$0` fixed** if `feeBasis ≥ $150` | `12.7%` under `$150`; **`7%` + `$0` fixed** if `feeBasis ≥ $150` | UK Business: `11.9%`; **`7%`** if `itemPrice ≥ £100` (fixed fee kept) |
| `handbags` | `flat_threshold` | `15%` ≤ `$2,000`; **`9%` flat** > `$2,000` | `13%` ≤ `$2,000`; **`7%` flat** > `$2,000` | UK Business: `12.9%` ≤ `£800`; `7%` above |
| `trading_cards` | `progressive` | `13.25%` ≤ `$7,500`; `2.35%` above | `12.35%` ≤ `$2,500`; `2.35%` above | UK Business: `10.9%` |
| `watches` | `progressive` | `15%` ≤ `$1k`; `6.5%` `$1k–$7.5k`; `3%` > `$7.5k` | `12.5%` ≤ `$1k`; `4%` `$1k–$5k`; `3%` > `$5k` | UK Business: `12.9%` ≤ `£750`; `3%` above |
| `jewelry` | `flat_threshold` | `15%` ≤ `$5,000`; **`9%` flat** > `$5,000` | `13%` ≤ `$5,000`; **`7%` flat** > `$5,000` | UK Business: `14.9%` ≤ `£1,000`; `4%` above |
| `books_media` | `progressive` | `15.3%` ≤ `$7,500`; `2.35%` above | `15.3%` ≤ `$2,500`; `2.35%` above | UK Business: `9.9%` |
| `coins_paper_money` | `progressive` | `13.25%` ≤ `$7,500`; `2.35%` above | `9%` ≤ `$4,000`; `2.35%` above | UK Business: `10.9%` ≤ `£450`; `3%` above |
| `bullion` | `flat_threshold` | `13.6%` ≤ `$7,500`; **`7%` flat** > `$7,500` | `7.5%` ≤ `$1.5k`; `5%` `$1.5k–$10k`; `4.5%` > `$10k` | UK Business: `10.9%` ≤ `£450`; `3%` above |
| `motors_parts` | `progressive` | `13.6%` ≤ `$7,500`; `2.35%` above | `11.5%` ≤ `$1,000`; `2.35%` above | UK Business: `9.5%` ≤ `£750`; `3%` above |
| `guitars_basses` | `progressive` | `6.7%` ≤ `$7,500`; `2.35%` above | `6.7%` ≤ `$2,500`; `2.35%` above | UK Business: `10.9%` |

---

## 4. Verified Deterministic Test Vectors (Use to Cross-Check Spreadsheets)

| Vector ID | Setup | Fee Basis | Variable FVF | Fixed Fee | Promo / ROF | Total Fees | Net Profit | Store Break-Even |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `us-jacket-0tax` | US `clothing_shoes`, `$50 + $8` ship, `$18.50` costs, `0%` tax, `0%` ad | `$58.00` | `$7.89` | `$0.40` | `$0.00` | `$8.29` | `$31.21` | `43` orders/mo (`$0.52` saved/order) |
| `us-jacket-8tax-5ad` | Same + `8%` tax, `5%` Promoted Listings Standard | `$62.64` | `$8.52` | `$0.40` | `$3.13` | `$12.05` | `$27.45` | `39` orders/mo (`$0.56` saved/order) |
| `us-jacket-basic-store` | Same + Basic Store (`12.7%`) | `$62.64` | `$7.96` | `$0.40` | `$3.13` | `$11.49` | `$28.01` | — |
| `us-sneaker-148` | US `athletic_shoes`, `$140 + $8` ship, `$74` costs, `0%` tax | `$148.00` | `$20.13` | `$0.40` | `$0.00` | `$20.53` | `$53.47` | — |
| `us-sneaker-150` | US `athletic_shoes`, `$142 + $8` ship, `$74` costs, `0%` tax | `$150.00` | `$12.00` | `$0.00` | `$0.00` | `$12.00` | `$64.00` | — |
| `uk-private-40` | UK Private `clothing_shoes`, `£40 + £3.50`, `£12` costs | `£43.50` | `£0.00` | `£0.00` | `£0.00` | `£0.00` | `£31.50` | Buyer protection ref: `£2.35` |
| `uk-business-40` | UK Business `clothing_shoes`, `£40 + £3.50`, `£12` costs | `£43.50` | `£5.18` | `£0.40` | `£0.15` ROF | `£5.73` | `£25.77` | — |

### Reverse-Solver Reference Outputs
- **Minimum listing price** for `$25.00` target net profit (`us-jacket-8tax-5ad` inputs): **`$46.94`** (+ `$8.00` buyer-paid shipping).
- **Max thrift buy cost** for `$20.00` target net profit (`$50 + $8` ship, `8%` tax, `5%` ad, `$8.50` ship/mailer costs): **`$17.45`**.

---

## 5. 2026 Free eBay Fee Calculator Feature Comparison (Publicly Verified)

*Checked live on `2026-12-22` (no logins used; symmetric Best Fit + Main Limitation per tool):*

| Free Calculator | Sales Tax in Fee Basis? | Promoted Listings & Store Tier? | Reverse Price / Target Profit? | Max Thrift Buy Cost & Store Break-Even? | Multi-Region (US + UK 0% Private / 0.35% ROF) | Cross-Platform Payout Table (Same Order)? | Best Fit & Main Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[AI Clothes Changer eBay Fee Calculator](https://aiclotheschange.net/ebay-fee-calculator)** | Yes (presets & custom %) | Yes (plus Top Rated Plus `-10%` & Below Standard `+6%`) | Yes (binary-search solver + `$150`/`£100` sneaker cliff snap) | Yes (dedicated Max Buy Cost mode + Basic Store break-even orders/mo) | Yes (US, UK 0% Private vs. Business + 0.35% ROF, CA, AU, DE) | Yes (US: Vinted, Depop, Mercari, StockX, Poshmark; regional presets for UK/DE/CA/AU) | **Best fit:** Clothing & sneaker resellers needing Reverse/Max Buy sourcing math, US/UK parity, and side-by-side resale payouts without login. **Main limitation:** Fixed-price focused (no Auction reserve/subtitle upgrade fee estimator or product-research database). |
| **[ZIK Analytics](https://www.zikanalytics.com/ebay-fee-calculator)** | Yes (`%` or fixed amount) | Yes (`Promotion %`, store tier, seller status) | Not surfaced on standard single-mode form | Break-even `%` reference for research dashboard | US-focused main page (`13.6%`, `$0.30` / `$0.35` insertion) | Single-platform (eBay) | **Best fit:** Sellers already using ZIK’s product-research suite who want fee math tied to dashboard metrics. **Main limitation:** No dedicated thrift Max Buy Cost mode or side-by-side Vinted/Depop/Poshmark payout table on the calculator page. |
| **[SaleCalc (eBay)](https://www.salecalc.com/ebay)** | Yes (`Sales tax %` + `Tax on shipping`) | Yes (`None`–`Anchor/Enterprise` + `Promoted listing %`) | Yes (documented desired-profit backward mode) | No dedicated thrift Max Buy Cost mode on main page | Separate regional pages | Separate single-platform tabs (Poshmark, Mercari, etc.) | **Best fit:** Sellers needing Auction vs. Fixed Price toggles, listing upgrade fees (reserve/subtitle), and itemized worksheets. **Main limitation:** Single-platform view per page; no visible `$150` sneaker-cliff reverse solver or instant cross-platform table. |
| **[FinalFeeCalc](https://www.finalfeecalc.com/)** | Yes (via optional field toggle) | Yes (via optional field toggles + Basic+ store) | Forward-focused form layout | Not prominently listed on main US page | Separate regional pages | Single-platform (eBay) | **Best fit:** Quick, minimal US final-value fee checks with optional toggles for Athletic Shoes, Books, and Bullion. **Main limitation:** Fewer sourcing workflows (no dedicated Max Buy Cost mode, Basic Store order-count break-even, or cross-platform payout table). |

---

## 6. Related Open Benchmarks & Live Tools

- **Interactive Calculator (Forward / Reverse / Max Buy):** [eBay Fee Calculator (2026)](https://aiclotheschange.net/ebay-fee-calculator)
- **eBay Hanger-to-3D White-Background Cover Workflow:** [AI ghost mannequin photography studio](https://aiclotheschange.net/ghost-mannequin-photography)
- **Parent Repo Benchmark:** [`README.md`](../README.md) · Corrections / PRs or data inquiries: `contact@aiclotheschange.net`

## Changelog
- `2026-12-22`: Added full 2026 eBay US/UK/CA/AU/DE schedule constants, 12-category matrix, deterministic test vectors verified against `2026-12-18` official fee tables, and 4-tool public feature comparison matrix.
