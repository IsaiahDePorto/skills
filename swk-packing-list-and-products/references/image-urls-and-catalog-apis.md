# SWK Product Image URLs, Catalog APIs & Asset Metadata

Empirically verified specification for resolving Stonewall Kitchen Family of Brands product images, web catalog metadata, and embedded studio/DAM metadata from packing-list `ITEM NO.` identifiers.

---

## 1. SFCC / Demandware DIS v2 URL Architecture (`www.stonewallkitchen.com`)

Stonewall Kitchen’s primary e-commerce storefront runs on **Salesforce Commerce Cloud (SFCC / Demandware)** behind Cloudflare (`Server: cloudflare`), using the **Dynamic Imaging Service (DIS) v2**.

### 1.1. Canonical URL Breakdown
```text
https://www.stonewallkitchen.com/dw/image/v2/BGFW_PRD/on/demandware.static/-/Sites-swk-catalog/default/dw5a018c82/images/191987.jpg?sw=1000&sh=1000&sm=fit
```

| Segment | Value / Pattern | Behavior & Notes |
| :--- | :--- | :--- |
| **Origin** | `https://www.stonewallkitchen.com` | Primary SFCC storefront. |
| **DIS Prefix** | `/dw/image/v2/BGFW_PRD` | DIS v2 transformation endpoint. `BGFW` = SWK realm ID; `_PRD` = Production instance. |
| **Static Root** | `/on/demandware.static/-/Sites-swk-catalog/default` | `-` (site-agnostic), `Sites-swk-catalog` (master catalog ID), `default` (fallback locale). **Note:** `Library-Sites-StonewallSharedLibrary` hosts marketing PDFs (`/pdfs/...`), not catalog product SKUs. |
| **Cache-Buster** | `/dw<8-hex-chars>` (e.g., `dw5a018c82`) | **Ignored by origin for lookup:** `dw00000000`, `dw12345678`, `v1234567890`, or **omitting the segment entirely** (`.../default/images/191987.jpg`) all resolve `HTTP 200`. It only keys CDN edge caching (`Cache-Control: public, max-age=2592000`), and Cloudflare may serve slightly different compressed byte sizes per token. |
| **Asset Subpath** | `/images/` or `/images/MDW/` | Case-sensitive (`MDW`, not `mdw`). Most brands sit flat in `/images/`. |
| **Filename** | `<stem>.jpg` | All verified SFCC product assets are `.jpg` (`.png`, `.jpeg`, `.webp`, `.JPG` return `404`). |
| **Query String** | `?sw=1000&sh=1000&sm=fit` | Server-side resize, crop, and compression directives. |

### 1.2. DIS Query Parameters
- **`sw` / `sh` (Scale Width / Height in px):** Target bounding box. DIS **upscales** smaller masters (e.g., `101305.jpg` has a `500×500` raw master and DIS upscales it to `1000×1000` when `?sw=1000&sh=1000&sm=fit` is requested). Omitting `sh` (e.g., `?sw=400`) scales proportionally.
- **`sm` (Scale Mode):**
  - `sm=fit`: Proportional fit inside `sw × sh` (e.g., `sw=800&sh=400&sm=fit` on a square master returns `400×400`).
  - `sm=cut`: Center-crops to exact `sw × sh` (`800×400`).
  - Invalid modes (e.g., `sm=c`) return `HTTP 400`.
- **`q` (JPEG Quality):** Adjusts compression (e.g., on `191987.jpg` at `1000×1000`: `q=50` → `106 KB`, default → `177 KB`, `q=95` → `396 KB`).
- **`sfrm` (Output Format):** `sfrm=jpg` is valid; `sfrm=webp` and `sfrm=png` return **`HTTP 404`** (cross-format transcoding is disabled).

### 1.3. Raw Unresized Master Bypass & Direct SKU HTML Shortcut
- **Raw Master Origin URL:** Remove `/dw/image/v2/BGFW_PRD` and the `dw...` token:
  ```text
  https://www.stonewallkitchen.com/on/demandware.static/-/Sites-swk-catalog/default/images/191987.jpg
  ```
  Serves the **original uploaded master JPEG** without DIS recompression (`Cache-Control: public, max-age=301`) and preserves embedded EXIF/IPTC/XMP metadata. Observed native master dimensions vary by vintage: `500×500` (`101305.jpg`), `1000×1000` (`4160020`), `1200×1200` (`130808.jpg`, `858081.jpg`, `4260187.jpg`), `1400×1400` (`M101305.jpg`), `1500×1500` (`814385.jpg`, `MDW/801008.jpg`), `1800×1800` (`191987.jpg`), `2400×2400` (`573059.jpg`, `607456.jpg`).
- **Direct SKU Web Page Shortcut:** Requesting `https://www.stonewallkitchen.com/<SKU>.html` issues a redirect to the canonical SEO product page if the item is active online (e.g., `573059.html` → `/red-tea-towel-573059.html`, `HTTP 200`), and returns `404` if discontinued or store-only (note: many discontinued SWK items return `404` on `.html` while their `.jpg` remains live in `Sites-swk-catalog`).

---

## 2. Directory Layout & Filename Conventions

### 2.1. `/images/` vs. `/images/MDW/` Split (Michel Design Works)
Testing all `368` unique MDW SKUs mirrored in Shopify against SFCC `Sites-swk-catalog`:
- **`/images/<SKU>.jpg` only:** `232` SKUs (e.g., `858081.jpg`, `814385.jpg`, `801008CS.jpg`, `807375.jpg`).
- **`/images/MDW/<SKU>.jpg` only:** `38` SKUs — concentrated in core/legacy `801`, `802`, `807`, `808`, `809`, `813`, `838` collections (e.g., `801008`, `801081`, `802008`, `802375`, `813008`, `813081`, `838375`). EXIF `Copyright` on `MDW/801008.jpg` reads `'Michel Design Works'` (pre-rebrand legacy upload), whereas root `/images/858081.jpg` reads `'(C) Stonewall Kitchen LLC'`.
- **Both paths:** `15` SKUs (e.g., `801189`, `814375`, `838008`).
- **Neither bare path:** `83` newer/variant SKUs (e.g., `_Front.jpg`, `_CS.jpg`, or Shopify-only 2025/2026 releases like `801447`, `801455`).

### 2.2. Suffixes, Prefixes & Brand-Specific Naming
| Pattern | Meaning & Behavior | Verified Examples |
| :--- | :--- | :--- |
| **`<SKU>.jpg`** | Primary single-variant product shot | `101305.jpg`, `191987.jpg`, `573059.jpg`, `651501.jpg`, `858081.jpg` |
| **`M<SKU>.jpg`** | **SFCC Master Product** grouping multiple sizes/packs; visually carries baked-in `"BEST SELLER"` / `"MULTIPLE SIZES"` callout badges | `M101305.jpg`, `M551109.jpg`, `M573059.jpg` |
| **`<SKU>CS.jpg` / `<SKU>_CS.jpg`** | Multi-unit Case / Pack image | `101305CS.jpg`, `801008CS.jpg`, `801441_CS.jpg` |
| **`<SKU>B.jpg`** | **MDW `B`-edition variant** — completely distinct artwork/colorway from base `<SKU>.jpg` (never `.0B`) | `814385B.jpg` vs. `814385.jpg` |
| **`<SKU>b.jpg` / `<SKU>c.jpg`** | Legacy secondary / lifestyle / back shots | `101305b.jpg`, `101305c.jpg`, `130808b.jpg`, `261601b.jpg`, `551109b.jpg` |
| **`<SKU>_ALT.jpg` / `alt` / `_alt1` / `_1` / `_Front`** | Modern gallery alternate / front views | `130808_ALT.jpg`, `300103alt.jpg`, `321604alt.jpg`, `370205alt.jpg`, `801441_Front.jpg`, `370202_alt1.jpg` |
| **Village Candle (`4FFSSSS`) — 3 patterns** | (1) Bare `<SKU>.jpg`; (2) `<SKU>silo.jpg` (studio cutout) + `<SKU>Glam.jpg` (lit lifestyle); (3) **SEO-slugged `<scent>-<form>-candle-<SKU>.jpg`** | `4260187.jpg`; `4120004silo.jpg` + `4120004Glam.jpg`; `cherry-blossom-medium-apothecary-candle-4160020.jpg`, `creamy-vanilla-medium-apothecary-candle-4160008.jpg` |
| **Napa Valley / Montebello / UA quirks** | Descriptive / seasonal filenames in newer Shopify/SFCC syncs | `NVN_Oil_OrganicSesame_375mL_311208.jpg`, `Penne_Alt.jpg`, `371902-spring-2025.jpg` |

**Village Candle Form-Slug Mapping (for SEO-slugged `4FFSSSS` filenames):**
- `416xxxx` → `medium-apothecary-candle`
- `417xxxx` → `medium-bowl-candle`
- `424xxxx` → `large-tumbler-candle`
- `426xxxx` → `large-apothecary-candle`

---

## 3. SKU-to-Image Normalization & Resolution Matrix

### 3.1. Deterministic Normalization Rules (Packing List `ITEM NO.` → Web Asset)
1. **Exclude Store Supplies Immediately:** `PKL*`, `PKM*`, `PKS*`, `PKC*`, `PKG*`, `PKT*`, `SGM*`, `COL*`, `GCARD*`, `577000`, supply `GIM*`, and fixture `GIM00487` are never in `Sites-swk-catalog` (`404`).
2. **Never Query by `RPRO No`:** Tested across 14 missing hard-good SKUs—`/<RPRO>.jpg` returns `404` 100% of the time.
3. **Strip Off-Price Prefixes (`IMP*`, `SND*`):**
   - `IMP101301` → `101301.jpg` (`200`)
   - `SND101333` → `101333.jpg` (`200`)
   - `IMP4160008` → `4160008` → `creamy-vanilla-medium-apothecary-candle-4160008.jpg` (`200`)
   - *(Note: generic assorted-scent buckets `IMP4FF0000` have no individual scent image.)*
4. **Convert 8-Digit VC Second Quality (`49FFSSSS` → `4FFSSSS`):**
   - Drop the `9` seconds digit: `49260187` → `4260187.jpg` (`200`).
5. **Strip Channel Suffixes (`AZ1`, `AZ2`):**
   - `141131AZ1` → `141131.jpg` (`200`).
6. **Map Bulk Master Packs (`RMM*`, `RMG*`) via Retail `8FFSSS` Twin:**
   - `RMM*` and `RMG*` return `404` verbatim. Map via scent code `SSS`: `RMM*` (Large Bath Soap Bar) → `802SSS`; `RMG*` (Hand Cream) → `838SSS` (2.5 oz, e.g., Blush Peony `375` → `MDW/838375.jpg`) or `813SSS` (1 oz).
7. **Account for Discontinued vs. Store-Only Hard Goods (`57xxxx` / `60xxxx` / `61xxxx`):**
   - **SWK-branded hard goods** frequently retain live SFCC images even when marked `Discontinued` in packing lists (e.g., `576770` Cutting Board, `607456`/`607457` Sheet Pans, `608167` Candle Lighter, `609756` Bowls, `610879` Charcuterie Cutlery, seasonal tea towels).
   - **Third-party retail-only hard goods** (e.g., *Tovolo* Flex-Core utensils `611577`/`611583`/`611585`/`611589`, *Outset Media* Go Fish `610296`, `610302` Multi-Use Torch, `610304` Harmonica Key Rings, `611359` Shark Key Ring, `611429` Oars Mug, `611481` Lobster Bookmark, seasonal ornaments/baskets) are brick-and-mortar store buys assigned internal POS SKUs without e-commerce listings. They return **`404` across SFCC, Shopify, and SWK sitemaps**; resolving images for them requires external lookup by description/manufacturer/UPC.

### 3.2. Recommended Automated Probe Waterfall
For any retail `ITEM NO.` after Step 1–6 normalization:
1. `GET/HEAD .../images/<SKU>.jpg`
2. If `8xxxxx`: probe `.../images/MDW/<SKU>.jpg`, then `.../images/<SKU>_Front.jpg`
3. If `4xxxxxx`: probe `.../images/<SKU>silo.jpg`, `.../images/<SKU>Glam.jpg`, or construct `<scent-slug>-<form-slug>-candle-<SKU>.jpg`
4. Fallback to Shopify JSON (`store.stonewallkitchen.com/search/suggest.json?q=<SKU>&resources[type]=product` or paginated `/products.json`) for UUID-suffixed or slugged filenames.

---

## 4. Parallel Storefronts, Catalog APIs & Embedded Metadata

### 4.1. Shopify Storefront (`store.stonewallkitchen.com`)
SWK operates a parallel Shopify storefront (`cdn.shopify.com/s/files/1/0832/8475/4678/files/<filename>?v=...`) containing `1,108` products (primarily active first-quality assortments; largely omits `IMP`/`SND`/`4926` seconds and older discontinued items).
- **Public JSON Endpoints (No Auth):**
  - Full paginated catalog: `https://store.stonewallkitchen.com/products.json?limit=250&page=1..N`
  - Single product: `https://store.stonewallkitchen.com/products/<handle>.json`
  - Predictive search: `https://store.stonewallkitchen.com/search/suggest.json?q=<SKU_or_title>&resources[type]=product`
- **Filename Inheritance:** Roughly ~80% of Shopify images preserve exact SFCC filenames (`801008.jpg`, `130808_ALT.jpg`, `370202_alt1.jpg`, `4120006silo.jpg`), while newer uploads append Shopify UUIDs (e.g., `551109_9559ee25-dfd5-41d0-95ea-4627e6b4c5c4.jpg`).
- **Rich Metadata Exposed:** `vendor`, hierarchical `product_type` (e.g., `Stonewall Kitchen > Kitchen & Home > Kitchen Linens`), `variants[].price`, `variants[].compare_at_price`, shipping weight (`variants[].grams`), `tags` (including supply-chain origin like `'Origin: India'` and `'has-sale-price'`), `published_at`, `updated_at`, and `images[]` dimensions (`width`, `height`).

### 4.1.1. Programmatic First Quality (FQ) Price Lookup
To pull current online retail prices for First Quality (`FQ`) products on the SWK website without authentication:
1. **Bulk / Full-Catalog Lookup (Preferred — Shopify JSON):**
   - Fetch `https://store.stonewallkitchen.com/products.json?limit=250&page=1..N` (stop when `products` is empty; ~5 pages cover all ~1,109 active products).
   - Match **`variants[].sku`** exactly against the normalized retail `ITEM NO.`:
     - `variants[].price`: current online retail price (string, e.g., `"8.95"`).
     - `variants[].compare_at_price`: original MSRP when the item is discounted online (or `null` when at full price).
2. **Single-SKU Lookup (Shopify Predictive Search + Product JSON):**
   - Query `https://store.stonewallkitchen.com/search/suggest.json?q=<SKU>&resources[type]=product`, extract `handle`, then fetch `https://store.stonewallkitchen.com/products/<handle>.json` and verify `variants[].sku == <SKU>` (required because `suggest.json` is predictive text search and can return multiple hits).
3. **SFCC Fallback (`www.stonewallkitchen.com/<SKU>.html` JSON-LD):**
   - If a SKU is missing from Shopify, request `https://www.stonewallkitchen.com/<SKU>.html` (follows `301` redirect to the canonical SEO product page) and parse `<script type="application/ld+json">` → `offers.price` (plus `offers.priceCurrency` and `offers.availability`).
4. **Coverage & Normalization:**
   - Only **active FQ e-commerce items** appear on `store.stonewallkitchen.com` / `www.stonewallkitchen.com`. Store-only third-party `60xxxx`/`61xxxx` buys, supplies (`PK*`/`SGM*`), and discontinued SKUs return `404` / no match.
   - To look up the FQ "compare at" MSRP for an off-price SKU, normalize first (`IMP101305` → `101305`, `49260187` → `4260187`).

### 4.2. Embedded Binary Metadata (Raw Static vs. DIS)
- **DIS (`/dw/image/v2/BGFW_PRD/...`) strips all EXIF, IPTC, XMP, and ICC data**, returning a minimal JFIF image.
- **Raw Static (`/on/demandware.static/-/Sites-swk-catalog/default/images/...`) preserves studio & DAM metadata** on many assets (especially hard goods and legacy files):
  - **EXIF:** Camera body (`Canon EOS 5D Mark IV`, `Canon EOS R5`), software (`Lightroom Classic`, `Photoshop CC`), shoot/edit timestamps (`DateTime`), `Artist` (e.g., `Michael Cabelin`), and ownership lineage in `Copyright` (`'Michel Design Works'` in `/images/MDW/` vs. `'(C) Stonewall Kitchen LLC'` / `'All Rights Reserved Stonewall Kitchen LLC'` at root).
  - **IPTC `(2, 25)` Keywords:** Internal workflow & taxonomy tags (e.g., `607456.jpg`: `['Kitchen Tools', '_ECOMM', '_KITCHEN & HOME', 'silo', 'web turnover']`; `608167.jpg`: `['_ECOMM', 'web turnover']`).
  - **XMP & ICC:** Lightroom/Photoshop edit history (`xmp:CreatorTool`, `photoshop:DateCreated`) and `sRGB IEC61966-2.1` profile.

### 4.3. Sitemaps & Canto DAM
- **XML Sitemaps (`www.stonewallkitchen.com`):** `sitemap_index.xml` → `sitemap_0-product.xml` (~495 active SFCC product `<loc>` URLs), `sitemap_1-category.xml`, `sitemap_2-content.xml`, `sitemap_3.xml`.
- **Canto DAM (`stonewallkitchen.canto.com`):** SWK's wholesale buyer asset portal (`WholesaleBuyersGuide.html`) allows SKU-level asset downloads for the SWK Family of Brands, but is login-gated and requires an invitation/activation code from SWK Wholesale (`1.888.326.5678`).
