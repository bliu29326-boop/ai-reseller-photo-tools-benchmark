# Vinted 2026 Fee Schedule & Verification Vectors (UK / US / EU)

> **TL;DR (Verified 2026-12-25 against Vinted Price Lists updated 2026-10-08):** Modeled in this [free 2026 Vinted fee calculator](https://aiclotheschange.net/vinted-fee-calculator), sellers pay **0% commission** on both Standard and Vinted Pro accounts across the UK, US, and EU. Buyers pay the mandatory **Vinted fee** (formerly Buyer Protection fee): **UK `3%–8% + £0.30–£0.80`** (incl. VAT), **US `5% + $0.70`**, and **EU `5% + €0.70`** (incl. VAT).

---

## 1. Official Source Registry

| Policy Area | Official Vinted URL | Last Audited |
| :--- | :--- | :--- |
| UK Price List (updated `2026-10-08`) | https://www.vinted.co.uk/pricelist | `2026-12-21` |
| US Price List (updated `2026-10-08`) | https://www.vinted.com/pricelist | `2026-12-21` |
| "Buyer Protection Fee" → "Vinted Fee" Rename Notice (`#1653`) | https://www.vinted.co.uk/help/1653 | `2026-12-21` |
| Is Selling on Vinted Free? (`0%` Seller Fee, `#373`) | https://www.vinted.co.uk/help/373-is-selling-on-vinted-free | `2026-12-21` |
| Vinted Pro (`0%` Commission, 14-Day Return Hold) | https://www.vinted.co.uk/pro | `2026-12-21` |
| Item Verification Eligibility (`£85+`, No Bundles/Pro Buyers, `#1147`) | https://www.vinted.co.uk/help/1147-item-verification-for-designer-items | `2026-12-21` |
| Item Bumps (3 or 7 Days, Re-upload After Cancel, `#340`) | https://www.vinted.co.uk/help/340-what-are-item-bumps | `2026-12-21` |
| UK Terms & Conditions §9 (Currency Conversion `1.2%` / `3%`) | https://www.vinted.co.uk/terms_and_conditions | `2026-12-21` |
| FR / DE Buyer Fee Help (`5% + €0.70` incl. VAT, `#342`) | https://www.vinted.fr/help/342-frais-de-protection-acheteurs · https://www.vinted.de/help/342 | `2026-12-21` |

---

## 2. Regional Fee Constants (`VINTED_REGIONS`)

| Market | Currency | Seller Commission | Buyer Vinted Fee Formula | Vinted Pro | Optional Verification (Buyer) | FX Conversion (§9) | Tax / VAT Basis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **United Kingdom (`uk`)** | `GBP` (`£`) | `0%` (Standard & Pro) | Range: **`3%–8% + £0.30–£0.80`** (mid preset `5% + £0.70`) | Yes (`14-day` hold) | `£10` Designer (`£85+`) · `£5` Electronics | `0%` / `1.2%` / `3%` | VAT included in fee |
| **United States (`us`)** | `USD` (`$`) | `0%` | Typically **`5% + $0.70`** | No | Not offered | Not modeled | Sales tax on `item + ship`; fee incl. tax on fee |
| **Eurozone (`eu`: FR, DE, ES, IT, NL…)** | `EUR` (`€`) | `0%` (Standard & Pro) | Typically **`5% + €0.70`** | Yes (`14-day` hold) | Not offered | `0%` / `1.2%` / `3%` | VAT included in fee |
| **Custom Currency (`custom`)** | User symbol | `0%` | Editable `% + fixed` (default `5% + 0.70`) | Yes | Not offered | `0%` / `1.2%` / `3%` | Per local Vinted Help Centre |

### Key Rule Constraints (Often Misstated by Outdated Calculators)
- **Rename Notice (`#1653`):** Renaming "Buyer Protection fee" to "Vinted fee" is a terminology update in Terms & Conditions; sellers still pay `0%` commission and the checkout formula stays unchanged.
- **Vinted Pro Commission (`0%`, NOT `5% + €0.30`):** Official Vinted Pro documentation lists `0%` commission on sales. The operational differences are a **14-day statutory withdrawal payout hold** after delivery (vs release on receipt confirmation or 2 days after delivery for Standard) and **Pro buyers cannot add Item Verification**.
- **UK Item Verification Gate (`#1147`):** Optional buyer-paid flat fee (`£10` Designer incl. hub shipping; `£5` Electronics). Designer Verification requires **`itemPrice >= £85`**. Disabled automatically on **multi-item bundles (`bundleItems > 1`)**, **Pro buyer accounts**, and **non-UK regions**.
- **Bundle Fixed-Fee Savings:** When buying `N` items in one order, the fixed component (`£0.30–£0.80`, `$0.70`, or `€0.70`) is charged **once per order**, saving `(N - 1) × fixedFee`.
- **Optional Seller Promo Spend:** Item Bumps (3 or 7 days) and Wardrobe Spotlight are dynamic at checkout and subtracted strictly from seller net profit. Per Help `#340`, canceling before shipment allows tapping "Re-upload item" to retain remaining Bump time.

---

## 3. Verified Deterministic Test Vectors

*Computed directly from `src/lib/calculators/vinted.ts` on `2026-12-25`:*

| Vector ID | Setup Summary | Seller Fee + Promo | Seller Net Profit (`Margin` / `ROI`) | Buyer Vinted Fee (`Low / Sel / High`) | Add-Ons (`Ver / FX / Tax`) | Buyer Checkout Total (`Low / Sel / High`) | Diagnostic |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `uk-mid-25` | UK `£25`, `1` item, mid tier, `£2.99` ship, `£6` COGS, `£0.50` supplies | `£0` + `£0` | `£18.50` (`74.00%` / `284.62%`) | `£1.05 / £1.95 / £2.80` | `—` | `£29.04 / £29.94 / £30.79` | Official UK spread = `£1.75` (`7%` of price) |
| `uk-designer-100` | UK `£100`, `£3.99` ship, `£35` COGS, `£1` supplies, Designer Ver, `1.2%` FX | `£0` + `£0` | `£64.00` (`64.00%` / `177.78%`) | `£3.30 / £5.70 / £8.80` | `£10.00 / £1.20 / —` | `£118.49 / £120.89 / £123.99` | Buyer pays `+£20.89` to `+£23.99` above item price |
| `uk-bundle-3` | UK `£45` (`3`-item bundle), `£3.99` ship, `£12` COGS, `£0.50` supplies, Designer Ver requested | `£0` + `£0` | `£32.50` (`72.22%` / `260.00%`) | `£1.65 / £2.95 / £4.40` | `£0` (blocked) | `£50.64 / £51.94 / £53.39` | Fixed fee saved = `£1.40`; Verification blocked (bundle rule `#1147`) |
| `uk-pro-85` | UK `£85` (**Pro**), `£3.49` ship, `£28` COGS, `£1` supplies, Designer Ver requested | `£0` + `£0` | `£56.00` (`65.88%` / `193.10%`) | `£2.85 / £4.95 / £7.60` | `£0` (blocked) | `£91.34 / £93.44 / £96.09` | Pro keeps `£56.00` (`0%` fee), 14-day hold; Ver blocked (Pro buyer) |
| `uk-bump-15` | UK `£15`, high tier, `£2.99` ship, `£3` COGS, `£0.50` supplies, `£1.50` Bump | `£0` + `£1.50` | `£10.00` (`66.67%` / `200.00%`) | `£0.75 / £2.00 / £2.00` | `—` | `£18.74 / £19.99 / £19.99` | Bump equals `10%` effective seller cost |
| `uk-elec-60` | UK `£60`, low tier, `£3.49` ship, `£20` COGS, `£0.50` supplies, Electronics Ver | `£0` + `£0` | `£39.50` (`65.83%` / `192.68%`) | `£2.10 / £2.10 / £5.60` | `£5.00 / — / —` | `£70.59 / £70.59 / £74.09` | Electronics Ver flat `£5` has no `£85` floor |
| `us-50-8tax` | US `$50`, `$6.49` ship, `$12` COGS, `$1` supplies, `8%` sales tax | `$0` + `$0` | `$37.00` (`74.00%` / `284.62%`) | `$3.20` (fixed formula) | `— / — / $4.52` | `$64.21` | Tax calculated on `$50 + $6.49 = $56.49` |
| `us-5-low` | US `$5`, `$4.99` ship, `$1` COGS, `$0.25` supplies, `0%` tax | `$0` + `$0` | `$3.75` (`75.00%` / `300.00%`) | `$0.95` (`19.0%` of item) | `—` | `$10.94` | Fixed `$0.70` makes buyer fee `19%` of `$5` price |
| `eu-50-fx3` | EU `€50`, `€4.99` ship, `€15` COGS, `€0.50` supplies, `3%` FX | `€0` + `€0` | `€34.50` (`69.00%` / `222.58%`) | `€3.20` (fixed formula) | `— / €1.50 / —` | `€59.69` | `3%` FX adds `€1.50` on item subtotal only |

### Same-Order Regional Net Profit Comparisons

- **UK `£25` (`uk-mid-25`, `£2.99` ship, `£6.50` costs):**
  - Vinted UK (`0%`): **`£18.50`** · eBay UK Private (`0%`): **`£18.50`** · Depop UK Organic (`£1.11` / `4.44%`): **`£17.39`** · eBay UK Business Clothing (`£3.83` / `15.32%`): **`£14.67`** · Depop UK `12%` Boosted (`£4.11` / `16.44%`): **`£14.39`**
- **US `$50` (`us-50-8tax`, `$6.49` ship, `8%` tax, `$13` costs):**
  - Vinted US (`0%`): **`$37.00`** · Depop US Organic (`$2.46` / `4.92%`): **`$34.54`** · Mercari US (`$5.65` / `11.30%`): **`$31.35`** · eBay US Standard (`$8.70` / `17.40%`): **`$28.30`** · Poshmark US (`$10.00` / `20.00%`): **`$27.00`**
- **EU `€50` (`eu-50-fx3`, `€4.99` ship, `€15.50` costs):**
  - Vinted EU (`0%`): **`€34.50`** · eBay DE Private (`0%`): **`€34.50`** · eBay DE Business Est. (`€6.59` / `13.18%`): **`€27.91`** · Depop EU `10% + PayPal` Est. (`€7.72` / `15.44%`): **`€26.78`**

### Reverse Pricing & Sourcing Solver Vectors

- **Reverse Buyer-Budget Cap — UK `£20.00` max checkout (`£2.99` ship):**
  - Mid-tier (`5% + £0.70`) max list price: **`£15.53`** → checkout `£20.00` (if UK assigns high tier `8% + £0.80`, checkout rises to `£20.56`)
  - Safe High-Tier (`8% + £0.80`) max list price: **`£15.01`** → worst-case checkout **`£20.00`** (`£19.45` at mid tier)
- **Reverse Buyer-Budget Cap — UK `£100.00` with Designer Verification ON (`£3.99` ship):**
  - Lands at **`£84.99`** (`£93.93` mid / `£96.58` high checkout, verification blocked) because **`£85.00`** triggers the `£10` flat Designer Verification fee and jumps checkout discontinuously to **`£103.94`** (mid) / **`£106.59`** (high).
- **Reverse Buyer-Budget Cap — EU `€25.00` max checkout (`€3.99` ship):** **`€19.34`** → checkout `€25.00`.
- **Reverse Target Profit — US `$30.00` net (`$12` COGS, `$1` supplies, `$2.50` Bump):** **`$45.50`**.
- **Max Thrift Buy Cost — UK `£35` sale (`£20` target net, `£0.50` supplies, `£1.50` Bump):** **`£13.00`**.

---

## 4. 2026 Free Vinted Fee Calculator Feature Comparison (Publicly Verified)

*Checked live via public SSR HTML on `2026-12-25` (no logins used; symmetric Best Fit + Main Limitation per tool):*

| Free Calculator | UK `3%–8% + £0.30–£0.80` Range? | Vinted Pro `0%` Toggle? | Verification (`£10`/`£5`) & FX (`1.2%`/`3%`)? | Reverse Buyer-Budget / Max Buy Cost? | Best Fit & Main Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[AI Clothes Changer Vinted Fee Calculator](https://aiclotheschange.net/vinted-fee-calculator)** | Yes (Low / Mid / High / Custom range output) | Yes (Standard vs Pro, `14-day` hold & block rules) | Yes (`£85+` Designer, Electronics, bundle/Pro blocks, Terms §9 FX) | Yes (Target Profit, Buyer-Budget Cap with Safe High-Tier, Max Buy Cost) | **Best fit:** UK/US/EU sellers modeling buyer checkout ceilings, verification cliffs, bundles, and 5-platform net profit with no login. **Main limitation:** Single order/bundle per pass (no CSV batch import or live Vinted order sync). |
| **[FeesCalculator.info (Vinted)](https://www.feescalculator.info/vinted-fee-calculator)** | Yes (`Low 3% + £0.30`, `UK 5% + £0.70`, `High 8% + £0.80`, Custom) | Not shown in static SSR excerpt | Live currency conversion noted; `£10`/`£5` verification not confirmed in SSR excerpt | Not confirmed in static SSR excerpt | **Best fit:** UK/EU sellers wanting preset low/mid/high fee buttons paired with a live FX rate converter. **Main limitation:** Static summary omits Vinted Pro payout rules, `#1147` verification eligibility gates, and reverse buyer-budget solving. |
| **[Flippd (Vinted)](https://getflippd.com/vinted-fee-calculator)** | Mentions `0%` seller fee; UK variable range not shown in SSR excerpt | Not shown in static SSR excerpt | Not confirmed in static SSR excerpt | Not confirmed in static SSR excerpt | **Best fit:** US resellers already using Flippd for multi-marketplace quick comparisons and resale bookkeeping. **Main limitation:** Public SSR page focuses on high-level US `0%` seller framing rather than official UK range, FX, or reverse-pricing math. |

---

## 5. Related Open Benchmarks & Live Vinted Workflow Tools

- **Interactive Calculator (UK Range / Pro / Verification / Buyer Budget):** [Vinted Fee Calculator (2026)](https://aiclotheschange.net/vinted-fee-calculator)
- **Tag-to-Copy Listing Writer (40–60 char titles + honest descriptions):** [Vinted description generator from tag photos](https://aiclotheschange.net/vinted-description-generator)
- **Pure `#FFFFFF` 3D Hollow Product Photos (2000px):** [AI ghost mannequin photography studio](https://aiclotheschange.net/ghost-mannequin-photography) (`3` free 2K credits on sign-in, `$1` Quick Trial for 4 photos, never-expiring packs from `$9.99` / 50 photos up to `$99.99` / 800 photos; optional annual subscriptions down to `$0.076/photo`)
- **Parent Repo Benchmark:** [`README.md`](../README.md) · Corrections / PRs: `contact@aiclotheschange.net`

## Changelog
- `2026-12-25`: Added Vinted 2026 Fee Schedule (`UK / US / EU`), `#1653` rename note, `#1147` `£85+` verification rules, Terms §9 FX matrix, 9 deterministic test vectors, and 3-tool SSR comparison.
