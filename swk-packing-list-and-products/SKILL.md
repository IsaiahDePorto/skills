---
name: swk-packing-list-and-products
description: Definitive specification for reading, extracting, validating, normalizing, and interpreting Stonewall Kitchen (SWK) Family of Brands retail packing lists (original warehouse PDFs, Past JSON archives, and Kittery-generated PDFs), SWK product/order taxonomies, physical shelf/pallet logistics (Uline H-1751-72, 16/17-box GMA pallet patterns, jar mold taxonomy), ERP codes (ISC, SL, ILC, vendors), store floor merchandising (seasonal stories, wall zoning, register cheat sheet, Redline/Blackline barcode marking, floor pallet signage), and SWK product image URLs & catalog APIs. Covers multi-page carton stitching, active vs. passive fields, SKU/RPRO grammars, brand and form/size/scent encodings, case-pack rules, quality tiers (FQ, IMP, SND, SSL), automated 4-stream PO decoding, SO/LP structure, historical JSON cleaning rules, SFCC DIS v2 image URL construction, SKU-to-image normalization/fallback waterfalls, Shopify JSON catalog lookups, and embedded EXIF/IPTC/XMP asset metadata for Kittery Store (000004 / KIT).
metadata:
  author: kittery-resources
  version: "2.2"
  store_code: "000004"
  store_abbrev: "KIT"
file_names:
    - references/document-and-json-specs.md
    - references/image-urls-and-catalog-apis.md
    - references/shelf-and-pallet-logistics.md
    - references/sku-po-and-product-taxonomy.md
    - references/store-floor-merchandising-and-pos.md
---

# SWK Packing Lists & Products Guide

Definitive reference for **Kittery Store (`000004` / `KIT` / `R204 KITRY`) — Stonewall Kitchen Family of Brands** across all three receiving artifacts and SWK's web/image catalogs:
1. **Original Warehouse Packing List PDFs** — Raw slips from the SWK warehouse (`PACKING LIST`).
2. **Past JSON Archives** (`Past JSON/*_DATA.json`) — Extracted `ListBundle` arrays (raw manifests + optional pipeline `notes`).
3. **Generated Packing List PDFs** (`Final Lists/*.pdf`) — Cleaned, re-sorted, annotated floor-ready PDFs built by `kittery_pdf_builder.py` (v2.1).
4. **Product Image & Catalog Endpoints** — SFCC DIS v2 (`www.stonewallkitchen.com`) and Shopify JSON (`store.stonewallkitchen.com`).

---

## 1. Artifact Identification

| Artifact | Visual / Structural Signature | Purpose |
| :--- | :--- | :--- |
| **Original Packing List PDF** | Top-left `PACKING LIST`; top-right `KITTERY STORE SWK FAMILY OF BRANDS` + `000004`; `Page X of N` top-right; 5-col table (`RPRO No`, `ITEM NO.`, `Quantity Shipped: Each / Case`, `ITEM DESCRIPTION`). Rows are strictly **ASCII-sorted ascending by `ITEM NO.`** (`0–9` before `A–Z`). | Raw warehouse source manifest. |
| **Past JSON (`*_DATA.json`)** | JSON array of `ListBundle` objects with keys `header`, `pages`, `rows`, `validation_warning`. | Historical archive & zero-cost PDF rebuild input. |
| **Generated Packing List PDF** | Dark-slate header (`#2C3E50`), 7-col table (`[Tags]`, `RPRO No`, `ITEM NO.`, `Each`, `Case`, `ITEM DESCRIPTION`, `Notes`), right-hand `Initials` box, bottom-right `Page X of Y` (per carton), `Carton No. X (Continued)` on cont. pages, zebra striping + 5-row dividers, optional napkin banners. | Floor receiving sheet (alphabetical by `desc`, napkins grouped/retitled, story/status notes applied). |

---

## 2. Core Parsing & Domain Invariants

Apply across **every** extraction, validation, or analysis task:

1. **Store ID `000004` Is NEVER a Carton Number:**
   - Printed top-right below `KITTERY STORE SWK FAMILY OF BRANDS` on every original page. Real carton IDs appear **only** in Page 1's metadata block (`LP` + 10 digits, e.g., `LP0001004327`).
2. **Multi-Page Carton Stitching (`Page 1 of N` → `Page N of N`):**
   - `Carton No.`, `PO`, `SO`, `Ship Via`, and dates appear **only on Page 1**. Continuation pages (`Page X of N`, `X > 1`) omit all shipment metadata and inherit the active `Carton No.` until the next `Page 1 of M`.
   - Trailing blank continuation pages (header only, zero rows) are valid — skip them without failing validation.
3. **Delivery Date = `Request Shipping Date` (`header.request_date`):**
   - Never anchor dates to the filename or `order_date`. Typical cadence is **Tue/Fri** (plus **Wednesday** deliveries starting ~Spring 2026 for most of the year except the very beginning of the year when 3 deliveries/week aren't needed, and Mon/Sat during Nov–Dec holiday peak); `1–17` cartons/day (median `8`).
   - **Data Completeness (System & MCP):** Delivery data prior to **December 11, 2026** is decent but **not comprehensive** and **excludes almost all Wednesday deliveries**. From **December 11, 2026 onward**, all delivery data should be included (barring occasional hard-to-prevent misses).
4. **Original Capture vs. Deduplication:**
   - Original PDF batches occasionally repeat identical carton slips (and once a verbatim `MASTER` summary slip). Capture all occurrences verbatim during extraction; deduplicate only in a dedicated downstream step by `(carton, row_fingerprint)` — never by date or filename.
5. **Blank `RPRO No` Is Valid; When Present, It Is 1–5 Digits & 1:1 with `ITEM NO.`:**
   - `RPRO No` ranges from **1 to 5 digits** (`3`–`35179`, strictly numeric). Never reject rows with blank `rpro` (`""`) — normal on supplies (`PK*`/`SGM*`/`GIM*`/`COL*`/`GCARD*`), many `19xxxx` gift baskets, unindexed home items, Amazon multipacks, and `IMP4FF0000` buckets.
   - `item_no` ↔ `rpro` is a **strict 1:1 bijection** across non-blank rows. Off-price twins (`IMP*`/`SND*`) **never** share an `RPRO` with their First-Quality base SKU.
6. **`Case = "-"` Means Loose-Picked; Integer `Case` Always Divides `Each`:**
   - Preserve `"-"` verbatim (do not coerce to `0` unless summing numeric cases). When `case` is an integer, `each % case == 0` holds **100%** of the time; `each / case` yields the SKU's standard case pack.
   - Loose-picks (`"-"`) occur on gift baskets (`19xxxx`), supplies, single items, **100%** of shippers/half-pallets, and partial bulk overruns (`IMP`/`SND`/`RMG`, up to hundreds of units).
7. **Shippers & Half-Pallets Count Display Units, Not Inner Jars:**
   - Cardboard shippers (`3755xx`, `4180075`) and HyVee half-pallets (`191613`, `191700`) record the **number of display units shipped** in `each` (e.g., `1`, `2`, `4`, `8`, `10`, `12` with `case = "-"`), not inner product units.
8. **Separate Supplies from Merchandise:**
   - Store supplies (`PKL*`, `PKM*`, `PKS*`, `PKC*`, `PKG*`, `PKT*`, `SGM*`, `COL*`, `GCARD*`, `577000`, and supply `GIM*`) ship almost exclusively on dedicated supply POs (`KITEXTRAS*`, `EXTRA*`, `KITJAR*`, `KITSHOPPERS*`) and represent ~1/3 of raw unit volume due to `13,560`-ticket rolls (`PKL01479`). Always exclude supplies from merchandise counts.
   - **Check `GIM*` descriptions:** `GIM00528` (Oval Blueberry Tin) and `GIM00533` (MDW Peace on Earth Kitchen Towel) are **RPRO-assigned retail merchandise**, not supplies; `GIM00487` is a store fixture (bookcase).
9. **Misrouted York (`YOR*`) Cartons:**
   - Cartons with `YOR*` POs belong to York Flagship (`R201 YORK`) and occasionally land in Kittery's PDFs. Flag or quarantine them in Kittery analytics.
10. **Pallets Cannot Be Inferred from Packing Lists Alone:**
    - `LP` numbers identify individual shipping containers/pick units (cartons, full pallets, half-pallets, shipper lots), not which mixed cartons were stacked on a shared delivery pallet. **However**, full-pallet/single-SKU `LP` quantities empirically follow standardized GMA `48"×40"` `Ti × Hi` layer counts (see [references/shelf-and-pallet-logistics.md](references/shelf-and-pallet-logistics.md)).
11. **Image Assets Key on Normalized `ITEM NO.`, Never `RPRO No`:**
    - Public SFCC/Shopify image filenames derive from normalized retail `ITEM NO.` values (stripping `IMP`/`SND`, channel suffixes like `AZ1`, or VC seconds digit `9`). `RPRO No` is strictly an internal Retail Pro POS ID and returns `404` on web image endpoints. Third-party store-only buys (`610xxx`–`611xxx` games, tools, Tovolo utensils, ornaments) and store supplies (`PK*`/`SGM*`) have **no** public `stonewallkitchen.com` image URLs.
12. **Physical Shelf & Pallet Logistics Follow Uline `H-1751-72` & GMA `48"×40"` Geometry:**
    - Kittery's black retail racks are **Uline `H-1751-72`** (`60" W × 24" D × 72" H`, `650 lb/shelf` cap, `4,800 lb` starter unit cap, never put loaded glass racks on casters due to the `1,000 lb` caster limit), outfitted with 6 shelves (`+2` `H-3188BL` shelves) and clear liners.
    - Double-stacked (`×2`, container height `≤ ~5.7"`) shelves average **`~0.64` shelves per open pallet layer**; single-stacked (`×1`, height `≥ ~6.3"`) average **`~1.20–1.30` shelves per open pallet layer**.

---

## 3. Quick Reference: Identifiers, Quality Tiers & Order Architecture

### 3.1. Order & Container Grammars
- **Automated POS PO (`KIT` + 13 digits):** `<STORE:3><MMDD:4><HHMM:4><SEQ:5>` (e.g., `KIT0924090625766`). `MMDD` always equals `order_date`; `HHMM` is morning run time (`06:28–10:17`); `SEQ` is a strictly monotonic chain-wide 5-digit counter. On nearly every order day, Kittery emits **2–4 automated POs** split deterministically into **4 POS replenishment streams**:
  1. **`OFFPRICE`** (`IMP*` + `SND*` across all brands) — immediately followed by:
  2. **`GIFT_MDW_VC`** (`19xxxx`, `4xxxxxx`, `57/60/61xxxx`, `65xxxx`, `8xxxxx`, `RMM`/`RMG`, plus gift/brine kits `3719xx`/`210510`, 9 impulse/coastal `55xxxx` SKUs, and `5625165`/`5625240`).
  3. **`PANTRY_SWH`** (core food `10`–`38`, `54xxxx`, `55xxxx`, legacy food `572877/573507/573933/573934`, plus 23 of 25 `5625xxx` Stonewall Home soaps/refills).
  4. **`SAMPLING_BULK`** (rare 1–2 row POs immediately before `PANTRY_SWH` for bulk sampling crackers/chips/pretzels: `553009`, `553927S`, `573490`).
- **Named Operational POs:** `KIT<TYPE><MMDDYY>` (or `2<MMDDYY>` for a same-day second PO). Top types: `KITIMP*` (100% IMP), `KITEXTRAS*` (100% supplies), `KITSSL*` (99.6% FQ near-code), `KITCANDLE*` (100% candles across MDW/VC/SWH), `KITCANDLESK2*` (100% VC IMP/SND), `KITPAL*`/`KITPALLET*`/`KITHALFPAL*` (bulk pallets), `KITHLFPAL*` (HyVee half-pallets), `KITMOCRA*` (FDA MoCRA MDW refills/bars), `KITSHIPPER*`, `KITGIFT*`, `KITADD*`, `KITSND*`, `YOR*`.
- **Sales Order (`SO`):** `A<7-digit ERP seq>-<3-digit release>` (e.g., `A4564566-001`). Strictly 1:1 with automated POs. `-001` is standard (median 1d lead time); `-002`/`-003` indicate staged/split releases (median 4d lead time).
- **Header Constants:** `ship_via` is **100% `HANDDELIVR`**; `backorders` is **100% `NO`**.

### 3.2. Quality Streams
| Stream | SKU Signal | Description Signal | PO Signal |
| :--- | :--- | :--- | :--- |
| **First Quality (`FQ`)** | Standard numeric, `RMM*`, `RMG*` | *(none)* | Auto `PANTRY_SWH`/`GIFT_MDW_VC`, `KITCANDLE*`, `KITADD*`, `KITGIFT*` |
| **Imperfect (`IMP`)** | `IMP` + base SKU (`IMP100405`, `IMP4160008`, `IMP4FF0000` generic VC buckets) | `Imp`, `VC IMP`/`Imp`, or `Imperfect` | `KITIMP*`, `KITCANDLESK2*`, Auto `OFFPRICE` |
| **Second Quality (`SND`)** | `SND` + base SKU, or `4926xxxx` (8-digit VC Lg Dome seconds) | `Snd`, `MDW Snd`, `VC SND` *(omitted on `SND1915xx`/`SND5411xx` Holiday Bouquet sets)* | `KITSND*`, `*SK2*`, `KITPAL*`, Auto `OFFPRICE` |
| **Short Shelf Life (`SSL`)** | Standard FQ base SKU (no prefix) | *(none)* | `KITSSL*`, `KITSSLPAL*`, `KITSSLSHIP*`, `KITPALLSSL*` |

- **`IMP*`** = In-house York/Wells production defects (`1013`, `1004`, `1113`, `4160`/`4170`); virtually always **SWK food** (`~85–90%` label defects such as askew or covering the etched SWK jar logo; next most common is `"softer than standard"`, plus rare missing ingredients/discoloration).
- **`SND*`** = Co-packer, overseas, packaging, or seasonal seconds (`3001` TF, `801`/`802`/`838` MDW, `5625`/`6501` SWH, `3760`/`3761` UA, `1915`/`5411` Gifts, `1012` Reserve/Farmhouse); can be any food or home-keeping item (non-MDW hard goods are virtually never `IMP`/`SND`).
- **`KITSSL*`** = Short-shelf-life clearance driven by ERP `SL` (`360–540d`: `5511` pancakes `480d`, `1411`/`1311`/`2518` sauces `540d`, `5530`/`5531` crackers `360d`; store flags stock within `~3–4` months of expiration).
- **POS Barcode Marking (`Redline` vs. `Blackline`):** **`Redline`** (red marker across barcode) marks `SSL` items without a fitting sale SKU so cashiers check the single-page **Cheat Sheet** under each register (keyed by `RPRO`); regular-date units of the same SKU have no mark. **`Blackline`** (black marker across barcode) disables the original barcode on `IMP`/`SND` items so cashiers scan the applied **printed Retail Pro tag** (`RPRO` + price). See [references/store-floor-merchandising-and-pos.md](references/store-floor-merchandising-and-pos.md).
- **Sales Data Scope & FQ vs. SSL Aggregation:** Store sales reports (e.g., `2026 Holiday (1).xlsx`) **only include seasonal story items**, excluding most rack merchandise, the Full Price wall, and floor pallets. Furthermore, because `SSL` units without a dedicated sale SKU ring under the **same `ITEM NO.` and `RPRO`** as `FQ` units (via manual register price override), **the sales data does NOT distinguish between FQ and SSL units of the same SKU** — both are combined into a single row's unit and net-sales totals.
- **Price-Ending Markdown Encoding (Last Cent Digit):** Only the **2nd digit after the decimal** encodes price status: **`0` or `5`** = **Full Price** (`$15.50`, `$19.00`, `$8.95`), while any other ending is a **Sale / Marked-Down** item stepping down from `9` (`9` = 1st markdown e.g. `$6.49`, `8` = 2nd e.g. `$4.98`, `7` = 3rd e.g. `$3.97`, `6` = 4th; even `.x5` full prices drop to `.x9` on the 1st markdown). See [references/store-floor-merchandising-and-pos.md](references/store-floor-merchandising-and-pos.md).

### 3.3. High-Level SKU Map
- **`10xxxx`–`38xxxx`:** SWK Core Pantry (`10`–`26`), Tillen Farms (`30`), Napa Valley (`31`), Montebello (`32`/`34`/`35`), Urban Accents (`37`), Vermont Coffee (`38`). **Digits 3–4 encode jar size or sub-line** (e.g., `1004`=4oz, `1311`/`1411`=11 fl oz, `1724`=24 fl oz, `3719`=UA gifts, `3755`=UA shippers).
- **`401xxxx`–`426xxxx` (7d) & `4926xxxx` (8d):** Village Candle (`4` + 2-digit form + 4-digit form-scoped scent).
- **`54xxxx`:** Co-brand & wholesale partners (`5411` Macy's, `5415` LLB, `5426` GTC, `5430` club jars, `5431` BJ's/Sam's, `5452` AH, `5470` LSF).
- **`55xxxx`:** SWK Baking Mixes, Crackers, Tea, Snacks, Confectionery.
- **`5625xxx` (7d) & `65xxxx` (6d):** Stonewall Home (`5625` soaps/lotions/refills; `6501` soap, `6515` bowl, `6516` apothecary jar, `6590` matches).
- **`57xxxx` / `60xxxx` / `61xxxx`:** Home, Kitchen & Lifestyle (`57xxxx` includes 4 legacy food SKUs + `573490` bulk pretzels + `577000` sampling napkins; `60xxxx`/`61xxxx` mixes SWK-branded e-commerce items with third-party store-only hard goods).
- **`8FFSSS` (+ optional `B`), `RMMxxxxx`, `RMGxxxxx`:** Michel Design Works — 37 distinct 3-digit `8FF` forms (top: `817` Luncheon Napkins, `814` Cocktail, `807` Hostess, `849` Travel Candle, `808` Room Spray, `810` Kitchen Towel, `831` Candle Jar, `801` Foaming Soap) + 3-digit cross-form scent code `SSS`. `B` = edition variant (never `.0B` on slips). `RMM` (`66/case`) & `RMG` (`125` or `336/case`) are **bulk factory master packs**, not general retail replacements.

### 3.4. Product Image URLs & Storefront Catalogs
- **SFCC DIS v2 Template:** `https://www.stonewallkitchen.com/dw/image/v2/BGFW_PRD/on/demandware.static/-/Sites-swk-catalog/default/dw00000000/images/<FILE>.jpg?sw=1000&sh=1000&sm=fit`
  - **Cache-Buster (`dw<8hex>`):** Origin ignores the hash (`dw00000000` or omitting the segment works); only CDN edge caching keys on it.
  - **Raw Unresized Master Bypass:** Drop `/dw/image/v2/BGFW_PRD` and `dw...` (`https://www.stonewallkitchen.com/on/demandware.static/-/Sites-swk-catalog/default/images/<FILE>.jpg`) to fetch the original unresized master (`500×500` to `2400×2400`) with EXIF/IPTC/XMP metadata intact.
  - **Subfolder Split:** Most SKUs sit at `/images/<SKU>.jpg`; legacy/core MDW items may sit at case-sensitive `/images/MDW/<SKU>.jpg`.
- **Shopify Mirror (`store.stonewallkitchen.com`):** `/products.json?limit=250&page=N` and `/search/suggest.json?q=<SKU>&resources[type]=product` expose structured JSON metadata (`vendor`, `product_type`, `price`, `grams`, `tags`) and CDN filenames (`cdn.shopify.com/s/files/1/0832/8475/4678/files/...`).
- **Programmatic FQ Price Lookup:** For active First Quality website items, fetch `https://store.stonewallkitchen.com/products.json?limit=250&page=1..N` (~5 pages for ~1,109 items) and match `variants[].sku` to read `price` and `compare_at_price` (or `suggest.json` → `/products/<handle>.json` for single SKUs; fallback: `https://www.stonewallkitchen.com/<SKU>.html` → JSON-LD `offers.price`). See [references/image-urls-and-catalog-apis.md](references/image-urls-and-catalog-apis.md).

---

## 4. Workflows & Quality Checklist

### Extracting Original Packing List PDFs
1. On every `Page 1 of N`, extract `Carton No.` (never `000004`), `Page 1 of N`, and passive metadata (`po`, `so`, `ship_via`, `order_date`, `request_date`, `cancel_date`, `backorders`).
2. Stitch continuation pages (`Page 2 of N`..`N of N`) onto the active carton; skip blank trailing continuation pages.
3. Extract `rpro` (allow `""`, 1–5 digits), `item_no`, `each` (int string), `case` (int string or `"-"`), and `desc` verbatim.
4. Capture duplicate cartons verbatim during extraction; run deduplication only as a downstream step.
5. **Verify:** No `000004` cartons · All `1..N` pages stitched · Blank `rpro` & `"-"` `case` preserved · `each % case == 0` for all integer `case` · No leaked JSON syntax · Original rows match ascending ASCII `item_no` order.

### Reading / Analyzing `Past JSON` Archives
1. Ignore `.zip` backups; sanitize any leaked schema fragments (`','notes':null`).
2. Deduplicate rebuild copies (`*_DATA_DATA.json`, `Save.json`, `*_Save_DATA.json`, `_v2`/`_v3`) and within-file duplicate cartons (incl. `MASTER`) by `(carton, row_fingerprint)`.
3. Stitch orphaned `"000004"` / `"Unknown_Carton"` continuation bundles (blank `po`/`request_date`) to the preceding carton via consecutive `pages`; note that a `Unknown_Carton` bundle *with* `po`/`request_date` is a valid Page 1 carton.
4. Check for `rpro`↔`item_no` swaps (6+ char/alpha `rpro` paired with 1–5 digit `item_no`) and note that `test_data_snapshot` rows were pre-sorted by `desc`.
5. Anchor dates on `header.request_date`; separate supplies and `YOR*` cartons from Kittery merchandise.

### Reading Generated PDFs (`Final Lists/*.pdf`)
1. Read header metadata from the left/middle columns; ignore the right-hand `Initials` box.
2. Skip shaded napkin separator banners (`Cocktail Napkins`, `Hostess Napkins`, `Luncheon Napkins`) when counting rows.
3. Remember descriptions are sorted alphabetically and napkins are retitled (`MDW The Shore Hostess Napkin` → `Hostess The Shore Napkin MDW`).

### Resolving Product Images & Web Metadata from Packing Lists
1. Skip store supplies (`PK*`, `SGM*`, `COL*`, `GCARD*`, `GIM00487`).
2. Normalize `ITEM NO.` to its base FQ retail SKU (strip `IMP`/`SND`, strip `AZ1`/`AZ2`, convert `49FFSSSS` → `4FFSSSS`, map `RMM`/`RMG` via `802SSS`/`838SSS` if applicable).
3. Probe SFCC DIS (`images/<SKU>.jpg`, then `images/MDW/<SKU>.jpg` for `8xxxxx`, `silo`/`Glam`/SEO slug `<scent>-<form>-candle-<SKU>.jpg` for `4xxxxxx`), then fall back to Shopify `/products.json` or `/search/suggest.json`.
4. Treat third-party `60xxxx`/`61xxxx` store-only buys (`404` on both SFCC and Shopify) as having no `stonewallkitchen.com` web asset; use external manufacturer/UPC search if imagery is required.

---

## 5. Detailed Reference Files

- [references/document-and-json-specs.md](references/document-and-json-specs.md) — Exact layouts for Original PDFs, `Past JSON` schema & historical cleaning catalog, Generated PDFs (`kittery_pdf_builder.py` v2.1), Notes/CSV rules, and delivery/lead-time calendars.
- [references/sku-po-and-product-taxonomy.md](references/sku-po-and-product-taxonomy.md) — Full store table, complete numeric/alpha SKU prefix & case-pack tables, all 37 MDW forms, Village Candle & Stonewall Home maps, supply SKUs, 4-stream auto-PO & named PO decoder, SO/LP partitioning, and description conventions.
- [references/shelf-and-pallet-logistics.md](references/shelf-and-pallet-logistics.md) — Uline `H-1751-72` rack specs, GMA `48"×40"` `16`-box vs. `17`-box cross-stacking rules, shelf-to-pallet conversion laws, jar-mold density effects, 23-mold (`M01–M23` + `M11b`) reference table, and empirical warehouse full-pallet `Ti×Hi` benchmarks.
- [references/image-urls-and-catalog-apis.md](references/image-urls-and-catalog-apis.md) — Complete SFCC DIS v2 URL anatomy & query parameters, raw static master bypass, `/images/` vs. `/images/MDW/` split, gallery/edition/Village Candle naming conventions, SKU-to-image resolution matrix (including third-party `61xxxx` store-only exclusions), Shopify JSON catalog APIs, and embedded EXIF/IPTC/XMP studio metadata.
- [references/store-floor-merchandising-and-pos.md](references/store-floor-merchandising-and-pos.md) — Kittery outlet role, Full Price `(FP)` vs. Sale `(S)` wall/story zoning, seasonal story lists (`SWK Item #`, `Item`, `Retail Pro`, `Retail`), single-page register Cheat Sheet & unbarcoded-item scan strip, `Redline` vs. `Blackline` barcode marking, and mandatory floor pallet `SALE` signage format.
