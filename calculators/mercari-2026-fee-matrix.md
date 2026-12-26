# Mercari US 2026 Fee Schedule, Shipping Tiers & Verification Vectors

> **TL;DR (Verified 2026-12-26 against live Mercari Help Center docs checked 2026-12-21):** Modeled in this [free 2026 Mercari fee calculator](https://aiclotheschange.net/mercari-fee-calculator), Mercari US charges sellers a flat **10% selling fee** on **`item price + buyer-paid shipping`** (`0%` payment processing, US state sales tax excluded), while buyers pay a separate **3.6% Buyer Protection fee** on the same base. Standard ACH Direct Deposit is **$0**, Instant Pay is **$3** (`$600/month` cap), and prepaid labels split into **Best Rate vs Standard Rate** effective **October 19, 2026**.

---

## 1. Official Source Registry

| Policy Area | Official Mercari Help Center URL | Effective / Last Audited |
| :--- | :--- | :--- |
| Fees on Mercari (`10%` Seller / `3.6%` Buyer / `$0` ACH / `$3` Instant Pay, `#169`) | https://www.mercari.com/us/help_center/article/169/ | Policy `2025-01-06` · Audited `2026-12-21` |
| Buyer Protection & 72-Hour Rating/Return Window (`#235`) | https://www.mercari.com/us/help_center/article/235/ | Audited `2026-12-21` |
| Best vs Standard Shipping Pricing Structure (`#632`) | https://www.mercari.com/us/help_center/article/632/ | Eff. `2026-10-19` · Audited `2026-12-21` |
| Prepaid Shipping Rate Change Announcement (`#485`) | https://www.mercari.com/us/help_center/article/485/ | Eff. `2026-10-19` · Audited `2026-12-21` |
| Overweight / Oversized Package Adjustments (`#172`) | https://www.mercari.com/us/help_center/article/172/ | Audited `2026-12-21` |
| Cancelations & 3-Business-Day Ship Window (`#251`) | https://www.mercari.com/us/help_center/article/251/ | Audited `2026-12-21` |

---

## 2. Core 2026 Mercari US Fee Constants (`src/lib/calculators/mercari.ts`)

| Fee Component | Payer | Rate / Amount | Exact Calculation Basis & Boundary Rules |
| :--- | :--- | :--- | :--- |
| **Listing Fee** | Seller | `$0.00` | Free to list on Mercari US |
| **Selling Fee** | Seller | **`10%`** flat | Applied to **`itemPrice + buyerPaidShipping`**; US state sales tax is **excluded** |
| **Payment Processing Fee** | Seller & Buyer | **`$0.00`** | Legacy `2.9% + $0.50` fee permanently eliminated effective `2025-01-06` |
| **Buyer Protection Fee** | Buyer | **`3.6%`** flat | Applied to **`itemPrice + buyerPaidShipping`** (excl. sales tax); `$0` deducted from seller payout |
| **Direct Deposit (ACH)** | Seller | **`$0.00`** | Free since `2025-01-06` (`1/day`, up to 5 business days); `$2` non-refundable fee only if bank rejects a failed deposit |
| **Instant Pay** | Seller | **`$3.00`** flat | Optional; capped at **`$600/month`** (`1/day`, ~30 min to eligible debit card, ID verification required) |
| **Mercari Authenticate** | Seller | **`$5.00`** / **`$15.00`** | Optional Real Authentication (`$5` photo verification + diamond badge; `$15` total with QR Certificate of Authenticity) |
| **Mercari Local** | — | Discontinued | Retired on current US listings (outdated calculators still listing it reflect legacy policies) |

### Pass-Through Shipping Accounting Rule (Frequent Calculator Bug)
- When the **buyer pays for a Mercari prepaid label (`buyer_prepaid`)**, Mercari keeps the buyer’s shipping payment directly to issue the carrier label. The seller does **not** receive `buyerPaidShipping` in cash—yet the `10%` selling fee still applies to `itemPrice + buyerPaidShipping`:
  - `feeBasis = itemPrice + buyerPaidShipping`
  - `sellingFee = round2(feeBasis * 0.10)`
  - `sellerPayout = itemPrice - sellingFee - payoutFee - authenticateFee` *(never `itemPrice + buyerPaidShipping - sellingFee`!)*
- Under **free shipping via Mercari prepaid label (`seller_prepaid`)**, `buyerPaidShipping = 0`, `sellingFee = round2(itemPrice * 0.10)`, and Mercari deducts `prepaidLabelCost` from `sellerPayout`.
- Under **free shipping on your own (`seller_own`, e.g., PirateShip)**, `buyerPaidShipping = 0`, `sellerPayout = itemPrice - sellingFee - payoutFee - authenticateFee`, and `ownShippingCost` is subtracted from `netProfit`.

---

## 3. October 19, 2026 Prepaid Shipping Matrix (`MERCARI_SHIPPING_PRESETS`)

*Official Mercari US rates per Help `#169`, `#632`, and `#485`. **Best Rate** requires packed volume `<= 1 cu ft` and longest side `<= 22"` (confirming "smaller than a shoebox" or entering exact parcel dimensions).*

| Preset ID | Weight Tier | Carrier & Service | Typical Apparel | Best Rate | Standard Rate | Best Rate Label Savings |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `usps-ga-4oz` | `4 oz (0.25 lb)` | USPS Ground Advantage | Light tee, tank, silk scarf, jewelry | **`$5.39`** | `$6.49` | `$1.10` |
| `usps-ga-8oz` | `8 oz (0.5 lb)` | USPS Ground Advantage | T-shirt, blouse, shorts, leggings | **`$5.99`** | `$7.49` | `$1.50` |
| `usps-ga-12oz` | `12 oz (0.75 lb)` | USPS Ground Advantage | Long-sleeve knit, dress, light joggers | **`$7.39`** | `$8.49` | `$1.10` |
| `usps-ga-1lb` | `1 lb` | USPS Ground Advantage | Jeans, light hoodie, cardigan | **`$7.99`** | `$8.99` | `$1.00` |
| `ups-surepost-1lb` | `1 lb` | UPS SurePost | Jeans / boxy parcel (economy) | **`$8.09`** | `$9.79` | `$1.70` |
| `ups-surepost-2lb` | `2 lb` | UPS SurePost | Heavy hoodie, denim jacket, sneakers | **`$8.49`** | `$9.99` | `$1.50` |
| `usps-ga-2lb` | `2 lb` | USPS Ground Advantage | Sneakers / jacket (faster USPS) | **`$13.09`** | `$14.99` | `$1.90` |
| `ups-surepost-3lb` | `3 lb` | UPS SurePost | Boots, winter coat, multi-item bundle | **`$8.69`** | `$10.49` | `$1.80` |
| `usps-ga-3lb` | `3 lb` | USPS Ground Advantage | Boots / coat via USPS Ground | **`$13.99`** | `$16.99` | `$3.00` |
| `ups-surepost-5lb` | `5 lb` | UPS SurePost | Heavy wool coat, leather boots, 4-item bundle | **`$9.39`** | `$12.99` | `$3.60` |
| `fedex-econ-5lb` | `5 lb` | FedEx Economy | 5 lb economy parcel | **`$9.39`** | `$12.99` | `$3.60` |
| `fedex-econ-10lb` | `10 lb` | FedEx Economy | Bulk clothing lot / large luggage box | **`$12.49`** | `$20.99` | `$8.50` |

### Smart Carrier Pick Savings (`findCheaperMercariPreset`)
- **2 lb USPS Best (`$13.09`) → UPS SurePost Best (`$8.49`):** Saves **`$4.60`** on the label and **`$0.46`** on the seller’s `10%` shipping-fee drag.
- **2 lb USPS Standard (`$14.99`) → UPS SurePost Best (`$8.49`):** Saves **`$6.50`** on the label and **`$0.65`** on seller fees.
- **8 oz USPS Standard (`$7.49`) → USPS Best (`$5.99`):** Saves **`$1.50`** on the label and **`$0.15`** on seller fees.

---

## 4. Verified Deterministic Test Vectors

*Computed directly from `src/lib/calculators/mercari.ts` and `src/lib/calculators/handoff.ts` on `2026-12-26` (using `8%` state sales tax where applicable):*

| Vector ID | Setup Summary | Fee Basis | Seller Deductions (`Eff %`) | Seller Payout | Net Profit (`Margin` / `ROI`) | Safe Floor | Buyer Total (`Pre-Tax` / `Incl. 8% Tax`) | Diagnostic |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `bp-50-1lb` | `$50`, buyer pays `$7.99` (1 lb Best), `$12` COGS, `$1` supplies, ACH | `$57.99` | `$5.80` (`11.60%`) | `$44.20` | `$31.20` (`62.40%` / `240.00%`) | `$15.34` | `$60.08` / `$64.72` | `$0.80` of fee comes from buyer’s `$7.99` label |
| `fs-50-1lb` | `$50`, seller-paid `$7.99` prepaid label (Free Ship), `$12` COGS, `$1` supplies | `$50.00` | `$5.00` (`10.00%`) | `$37.01` | `$24.01` (`48.02%` / `114.39%`) | `$23.33` | `$51.80` / `$55.80` | Absorbing `$7.99` label cuts net profit by `$7.19` |
| `fs-parity-5799` | `$57.99`, seller-paid `$7.99` prepaid label (Free Ship parity), `$12` COGS, `$1` supplies | `$57.99` | `$5.80` (`10.00%`) | `$44.20` | `$31.20` (`53.80%` / `148.64%`) | `$23.33` | `$60.08` / `$64.72` | Exact payout (`$44.20`), profit (`$31.20`) & buyer total (`$60.08`) parity with `bp-50-1lb` |
| `own-50-pirateship` | `$50`, own label `$5.50` (Free Ship), `$12` COGS, `$1` supplies | `$50.00` | `$5.00` (`10.00%`) | `$45.00` | `$26.50` (`53.00%` / `143.24%`) | `$20.56` | `$51.80` / `$55.80` | Own `$5.50` label paid off-platform (`$45.00` hits bank) |
| `bp-100-2lb-ups` | `$100`, buyer pays `$8.49` (2 lb UPS Best), `$30` COGS, `$1` supplies | `$108.49` | `$10.85` (`10.85%`) | `$89.15` | `$58.15` (`58.15%` / `187.58%`) | `$35.39` | `$112.40` / `$121.08` | `$4.60` cheaper for buyer & `+$0.46` seller profit vs USPS 2 lb |
| `bp-100-2lb-usps` | `$100`, buyer pays `$13.09` (2 lb USPS Best), `$30` COGS, `$1` supplies | `$113.09` | `$11.31` (`11.31%`) | `$88.69` | `$57.69` (`57.69%` / `186.10%`) | `$35.90` | `$117.16` / `$126.21` | `shippingFeeImpact = $1.31` (`+$0.46` vs UPS SurePost) |
| `bp-20-instant` | `$20`, buyer pays `$5.99` (8 oz Best), `$4` COGS, `$0.50` supplies, **`$3` Instant Pay** | `$25.99` | `$5.60` (`28.00%`) | `$14.40` | `$9.90` (`49.50%` / `220.00%`) | `$9.00` | `$26.93` / `$29.01` | `$3` Instant Pay alone eats `15%` of a `$20` flip |
| `bp-700-cap-auth` | `$700`, buyer pays `$8.49`, `$320` COGS, `$2` supplies, Instant Pay + `$15` Auth Cert | `$708.49` | `$88.85` (`12.69%`) | `$611.15` | `$289.15` (`41.31%` / `89.80%`) | `$378.73` | `$734.00` / `$790.68` | **`exceedsInstantPayCap = true`** (`$611.15 > $600/mo` limit) |
| `bp-15-4oz` | `$15`, buyer pays `$5.39` (4 oz Best), `$3` COGS, `$0.50` supplies, ACH | `$20.39` | `$2.04` (`13.60%`) | `$12.96` | `$9.46` (`63.07%` / `270.29%`) | `$4.49` | `$21.12` / `$22.75` | Shipping adds `3.60` percentage points to effective seller fee |

### Promote (`-5%`) & Offer (`-10%` to `-25%`) Sensitivity Matrix (`bp-50-1lb` Base)
*At `$50` list, `$7.99` buyer-paid 1 lb Best label, `$12` COGS, `$1` supplies, `$0` ACH (`Safe Floor = $15.34`):*
- **Promote `-5%` (`$47.50`):** `$5.55` fee → **`$28.95`** net profit (`60.95%` margin)
- **Offer to Likers `-10%` (`$45.00`):** `$5.30` fee → **`$26.70`** net profit (`59.33%` margin)
- **Buyer Offer `-20%` (`$40.00`):** `$4.80` fee → **`$22.20`** net profit (`55.50%` margin)
- **Max Buyer Offer `-25%` (`$37.50`):** `$4.55` fee → **`$19.95`** net profit (`53.20%` margin)

### Same-Order 5-Platform US Net Profit Comparison (`$50` Item, `$7.99` Ship, `8%` Tax, `$13` Costs)
- **Vinted US (`0%` seller):** `$0.00` fee → **`$37.00`** net (`$61.19` buyer pre-tax)
- **Depop US (Unboosted):** `$2.52` fee (`5.04%`) → **`$34.48`** net (`$61.49` buyer pre-tax)
- **Mercari US (`$0` ACH):** `$5.80` fee (`11.60%`) → **`$31.20`** net (`$60.08` buyer pre-tax)
- **eBay US (Apparel):** `$8.92` fee (`17.84%`) → **`$28.08`** net (`$57.99` buyer pre-tax)
- **Poshmark US (`20%`):** `$10.00` fee (`20.00%`) → **`$27.00`** net (`$56.49` buyer pre-tax w/ `$6.49` label)

### Reverse Pricing & Sourcing Solver Reference Outputs (`$7.99` 1 lb Label, `8%` Tax, `$1` Supplies)
- **Reverse Price for `$30.00` Target Net (`$12` COGS, buyer pays `$7.99`):** **`$48.67`** (`$5.67` fee → `$30.00` net)
- **Reverse Buyer-Budget Cap for `$50.00` Total (buyer pays `$7.99`):** Pre-tax max list **`$40.27`** (`$50.00` pre-tax) · Including `8%` sales tax **`$36.81`** (`$49.99` total)
- **Max Thrift Buy Cost (`$50` sale):**
  - Target `$25.00` profit (`buyer_prepaid`): **`$18.20`**
  - Minimum `150%` ROI (`buyer_prepaid`): **`$16.68`** (`$26.52` net)
  - Minimum `150%` ROI (`seller_prepaid` Free Ship, `$7.99` label in invested basis): **`$9.01`** (`$27.00` net)

---

## 5. 2026 Free Mercari Fee Calculator Feature Comparison (Publicly Verified)

*Checked live via public SSR HTML on `2026-12-26` (no logins used; symmetric Best Fit + Main Limitation per tool):*

| Free Calculator | `10%` on Item + Buyer Ship & Pass-Through Payout? | `3.6%` Buyer Protection & Oct 19, 2026 Best vs Std Labels? | `$0` ACH vs `$3` Instant Pay & `$5/$15` Authenticate? | Reverse Price / Buyer Budget / Min-ROI Sourcing? | Best Fit & Main Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[AI Clothes Changer Mercari Fee Calculator](https://aiclotheschange.net/mercari-fee-calculator)** | Yes (isolates `shippingFeeImpact` & Free-Ship parity math) | Yes (`3.6%` buyer view + all 12 Oct 19, 2026 presets & Smart Carrier Pick) | Yes (`$0` ACH, `$3` Instant Pay w/ `$600` cap alert, `$5/$15` Authenticate) | Yes (Target Profit, Buyer Budget, Max Buy `$` & Min-ROI `%`, Promote `-5%` / Offer matrix) | **Best fit:** US resellers modeling Oct 2026 shipping tiers, carrier switches, Promote/Offer floors, and cross-platform profit with no login. **Main limitation:** Single-SKU calculation per pass (no CSV bulk import or Mercari account payout sync). |
| **[ResellCalcs (Mercari)](https://resellcalcs.com/mercari-fee-calculator/)** | Yes (explicit pass-through postage & Buyer Pays vs Free Ship comparison) | `10%` seller focus; Oct 19, 2026 Best vs Standard presets & `3.6%` buyer view not shown in SSR summary | Yes (`$0` ACH Direct Deposit vs `$3.00` Instant Pay); Authenticate not shown in SSR summary | Yes (Forward Profit + Reverse Target Price + Flip Log; no Min-ROI sourcing mode noted in SSR) | **Best fit:** Multi-platform resellers wanting clean pass-through postage math, Flip Log saving, and quick ACH vs Instant Pay toggles. **Main limitation:** Public SSR summary omits Oct 2026 Best vs Standard carrier presets, `3.6%` buyer checkout solver, and `$5/$15` Authenticate. |
| **[Flippd (Mercari)](https://getflippd.com/mercari-fee-calculator)** | Notes flat `10%` & eliminated `2.9% + $0.50`; FAQ cites `$5` on `$50` without explicit shipping fee split | Public SSR quotes legacy `$4.99–$15.50` labels & discontinued Local pickup | Not detailed in static SSR excerpt | High-level ROI & cross-platform comparison noted in SSR | **Best fit:** Resellers already using Flippd for quick ballpark Mercari checks alongside estate/thrift bookkeeping. **Main limitation:** Public SSR copy still references legacy `$4.99` labels and discontinued Mercari Local rather than Oct 2026 Best vs Standard rates. |

---

## 6. Related Open Benchmarks & Live Reseller Workflow Tools

- **Interactive Calculator (10% / 3.6% / Oct 2026 Labels / Offer Floors):** [Mercari Fee Calculator (2026)](https://aiclotheschange.net/mercari-fee-calculator)
- **3:4 Portrait AI Model Covers for Cross-Listing:** [Poshmark AI photos studio](https://aiclotheschange.net/poshmark-ai-photos) (`1500×2000px` 2K HD, 10-item single-model batch ZIP; `3` free 2K credits on sign-in, `$1` Quick Trial for 4 photos, never-expiring packs from `$9.99` / 50 photos up to `$99.99` / 800 photos; optional annual plans down to `$0.076/photo`)
- **All Free Seller Studios & Fee Calculators:** [AI Clothes Changer Reseller Tools Directory](https://aiclotheschange.net/tools)
- **Parent Repo Benchmark:** [`README.md`](../README.md) · Corrections / PRs: `contact@aiclotheschange.net`

## Changelog
- `2026-12-26`: Added Mercari US 2026 Fee Schedule (`10%` seller / `3.6%` buyer / `$0` ACH / `$3` Instant Pay), October 19, 2026 Best vs Standard 12-preset label matrix, Smart Carrier Pick math, 9 deterministic test vectors, Promote/Offer floor matrix, and 3-tool SSR comparison.
