# SWK SKU, Product, PO, SO & Carton Taxonomy

Empirically verified identifier grammars, product encodings, case packs, and order routing rules across Kittery Store (`000004` / `KIT`) receiving archives.

*(For SFCC DIS v2 / Shopify image URL construction, SKU-to-image normalization, and embedded/catalog metadata, see [references/image-urls-and-catalog-apis.md](image-urls-and-catalog-apis.md).)*

---

## 1. SWK Family of Brands Store Network

| 3-Letter Code | Store Name | ERP Retail ID | Packing List Store ID | Notes |
| :---: | :--- | :---: | :---: | :--- |
| **`KIT`** | **Kittery** *(Primary)* | `R204 KITRY` | **`000004`** | High-velocity outlet; heavy `IMP`/`SND`/`SSL` volume. |
| `YOR` | York (Flagship) | `R201 YORK` | *(York)* | `YOR*` POs in Kittery files are misrouted York slips. |
| `CAM` | Camden | `R203 CAMDN` | — | Sister store. |
| `NCS` | North Conway | `R207 NCON` | — | Sister store. |
| `NPT` | Newburyport, MA | `R214 NEWBPT` | — | Sister store. |
| `RDG` | Rochester | `R215 ROCH` | — | Sister store. |
| `PTL` | Portland | `R220 PORTL2` | — | Sister store. |

---

## 2. Numeric Merchandise SKUs (`10xxxx`–`65xxxx`)

### 2.1. SWK Core Pantry, Specialty Brands & Wholesale (`XXYYzz`: `XX` = Line, `YY` = Size / Sub-Line)
| Prefix | Brand / Category | Digits 3–4 (`YY`) Encoding | Standard Case Pack (`each/case`) |
| :---: | :--- | :--- | :--- |
| **`10YYzz`** | **SWK Jams, Jellies, Marmalades** | `04`=3.75–4oz mini, `08`=8.5oz, `12`=Reserve/12oz, `13`=12–13oz classic, `14`=12.5oz | `1004`: **`24`** *(Farmhouse `SND100484–486` = `6`)*; `1008`/`1012`/`1013`/`1014`: **`12`** *(18.5–20oz Farmhouse `IMP/SND1012xx` = `6`)* |
| **`1113zz`** | **SWK Aiolis & Mayo** | `13` = 10.25–10.5oz aioli jar | **`12`** (100%) |
| **`12YYzz`** | **SWK Mustards** | `03`=3.5–3.75oz mini, `08`=7.75–8.5oz | `1203`: **`24`**; `1208`: **`12`** |
| **`13YYzz`** | **SWK Toppers, Chutneys, Grille Sauces** | `04`=4.5oz cheese topper, `08`=8–8.5oz chutney, `11`=11 fl oz grille bottle, `12`=12–12.25oz cranberry | `1304`: **`6`**; `1308`: **`12`**; `1311`: **`6`**; `1312`: **`12`** |
| **`1411zz`** | **SWK Salad Dressings** | `11` = 11 fl oz bottle | **`6`** (98%) |
| **`1508zz`** | **SWK Bread Spreads, Tartar, Cocktail, Taco** | `08` = 7.5–8.25oz jar | **`12`** (100%) |
| **`1610zz`** | **SWK Dessert Sauces, Curds, Butters** | `10` = 11.5–12.5oz dessert jar mold | **`12`** (100%) |
| **`17YYzz`** | **SWK Syrups & Cocktail Mixers** | `08`=8.5 fl oz syrup, `16`=16 fl oz syrup, `24`=24 fl oz mixer | `1708`: **`12`**; `1724`: **`6`** (100%) |
| **`1808zz`** | **SWK Dipping Sauces** | `08` = 8.75–9oz jar | **`12`** (100%) |
| **`19YYzz`** | **SWK Gift Baskets, Trees & Displays** | `04`/`05`=Grab & Go, `15`=Holiday/Partner trees, `16`/`17`=HyVee Half-Pallets (`191613`, `191700`), `18`=Reserve/Single-Batch | **`6`** (most cased), `12`/`4` rare; **`36.9%` loose (`"-"`)**; many blank RPRO |
| **`21YYzz`** | **SWK Dry Rubs & Brine Kits** | `03`=3oz rub tin, `05`=mulling spice/brine/stuffing | **`6`** (100%) |
| **`2203zz`** | **Display Fixtures** | `220341` Waffle Cookie Display Rack | Loose (`"-"`) |
| **`2518zz`** | **SWK Simmering/Pasta/Slaws/Hollandaise** | `18` = `17.75–20.5 oz` pasta/simmering sauces (`19×7×1` tall jar) vs. `251844–46` (`8.8 oz` Bearnaise/Hollandaise/Truffle Hollandaise, squat jar shipping up to `200` cases on half/SSL pallets) | **`6`** (100%) |
| **`2616zz`** | **SWK Salsas, Relishes, Quesos, Ketchup** | `16` = 15.75–17oz jar line | **`6`** (99.5%; `IMP261602` = `12`) |
| **`30YYzz`** | **Tillen Farms (`TF`)** | `01`=Pickled Veg (**4–5 physical jar molds:** `300100–06` `12 oz` tall skinny `21×8×1`; `300107/15` baby cucumbers `20×8×2`, `272 cs/pal`; `300110–12` `18.3 oz` wide `16×6×2`; `300113–14` `10.58 oz` stuffed peppers, `330 cs/pal`; `300109` `25 oz` Bloody Mary Medley), `02`=Cherries/Peels, `03`=Olives, `05`=6-Packs, `08`=8 fl oz Syrup | `3001`–`3003`/`3008`: **`6`** (100%); `3005`: loose |
| **`31YYzz`** | **Napa Valley Naturals** | `01`=1 gal, `12`=12.7 fl oz, `25`=25.4 fl oz, `35`=35 lb, `50`=50.8 fl oz | `3101`: **`4`**; `3112`: **`6`** *(12 rare)* |
| **`32YYzz` / `3425zz`** | **Montebello / Nunez de Prado** | `3216`=1 lb pasta, `3250`=500ml (16.9 fl oz), `3275`/`3425`=750ml (25.4 fl oz) | `3216`: **`12`** (100%) |
| **`3500zz`** | **Montebello Amazon 4-Packs** | `350018–20` (Linguini/Penne/Conchiglie 4-packs) | Blank RPRO |
| **`37YYzz`** | **Urban Accents (`UA`)** | `02`=Dryglaze/Dip Mix, `03`=Plant Based, `04`=Spice Jars & Seasonings, `10`=10oz Stuffing, `12`=12oz Sauces, `16`=16oz Popcorn, `19`=Gift Sets/Brine Kits, `55`=48-unit Shippers, `60`/`61`=Canadian (`CNDN`) & Bulk 12pk | `3702`/`03`/`12`/`16`/`19`: **`6`**; `3704`: **`4`** (spice jars/rubs) vs **`6`** (seasoning shakers); `3755`: **`"-"`**; `3760`/`61`: **`12`** |
| **`38YYzz`** | **Vermont Coffee Co. (`VCC`)** | `00`=10ct Pods, `03`=3oz Frac, `10`=10oz, `12`=12oz, `16`=16oz | `3800`/`3812`: **`6`**; **`3816`: `5`** (100%) |
| **`54YYzz`** | **Co-Branded & Wholesale Partners** | `5411`=Macy's Holiday Bouquets, `5415`=L.L.Bean (`LLB`), `5422`=Caramel Butterscotch, `5426`=`GTC` Relish, `5430`=19.75–30oz club jars, `5431`=BJ's & Sam's Club trees (`543113`/`543114` Sam's Club Jam Trees = `48 cs / 384 u` pallets), `5452`=`AH`, `5470`=Legal Sea Foods (`LSF`) | `5411`/`5426`/`5430`: **`6`**; **`543113`/`543114`**: **`8`**; `5422`: **`12`**; `5452`/`5470`: **`6` or `12`** |
| **`55YYzz`** | **SWK Baking, Crackers, Tea, Candy, Snacks** | Cohort/category blocks: `5511`/`23`/`25`/`26`/`31`/`33`/`42` Baking Mixes; `5512` Peanut Butter & 2oz Sampling Crackers (`551219`/`551222`); `5516`/`40`/`41` Tea; `5530`/`45` Crackers (`553009` Bulk); `5535`–`48` Snacks & Confections; **`5547xx`** (`Lamarca & Sons` bakery & `Balfour Farm` cheese) = fresh resale SKUs for York Flagship's permanent charcuterie counter | **`6`** (61%), **`12`** (31%), `553009` Bulk Crackers = **`8`**, `553166` Peppermint Bark 1oz = **`42`**, `24`/`20` rare |
| **`57xxxx` / `60xxxx` / `61xxxx`** | **Home, Kitchen & Lifestyle** | `60xxxx`/`61xxxx` assigned chronologically with RPRO; blends SWK-branded e-commerce goods with third-party brick-and-mortar retail buys (e.g., Tovolo, Outset Media, ornaments/novelties with no `stonewallkitchen.com` web listing). **`57xxxx` is a mixed legacy prefix** containing 4 food SKUs (`572877`, `573507`, `573933` Artichoke Pesto 8oz & `573934` Basil Pesto 8oz using a **narrow `~2.27"` jar (`~25×10×2`)**, distinct from the wider `1208`/`1308`/`1508`/`1808` 8oz mold `21×8×2`), bulk sampling pretzels (`573490`), and sampling napkins (`577000`) alongside homeware. | Varied (`2`, `4`, `6`, `12`); `57xxxx` `31%` loose, `60/61` ~`10%` loose |

### 2.2. Village Candle (`4FFSSSS` 7-Digit & `49FFSSSS` 8-Digit Seconds)
`4` + 2-digit Form (`FF`) + 4-digit Fragrance (`SSSS`). Fragrance IDs are **scoped per form** (not shared across forms). **`0000`** is the generic assorted-scent imperfect bucket (`IMP4FF0000`).
- `401xxxx`: Mini Votive Clear Lid (`16/case`)
- `402xxxx`: **`40200xx`** = Traditions Wrapped Votive (**`24/case`**); **`40201xx`** = Traditions Melt (**`8/case`**)
- `410xxxx`: Sm Silver/Black Lid (`4/case`)
- `411xxxx`: Traditions Sm Dome (`3/case`)
- `413xxxx`: Citronella 11 oz Tin (`IMP4130000`)
- `416xxxx`: `4160xxx` = Med Dome / Med Apothecary (`3/case`); **`4165xxx`** = Mercury Glass (`3/case`)
- `417xxxx`: Bowl / Med Bowl Black Lid (`3/case`)
- `418xxxx`: Med Tumbler / Med Silver Lid (`3/case`; `4180075` = 36-pc Shipper, `case = "-"`)
- `424xxxx`: Lg Tumbler / Lg Silver Lid (`3/case`)
- `426xxxx`: Traditions Lg Dome (**`3/case`**) vs. **`4926xxxx`**: VC SND Lg Dome (**`6/case`**)

### 2.3. Stonewall Home (`5625xxx` 7-Digit & `65FFSS` 6-Digit)
- **`5625xxx`:** Sequential scent clusters (consecutive IDs separate Hand Soap, Lotion, Dish Soap, Candle, Refill; monotonically tracks `RPRO`). Standard case pack is **`6/case`** (*exception:* `SND5625xxx` Dish Soap ships at **`12/case`**).
  - **Bottle Size Cutoff:** `5625012`–`5625301` are legacy **16.9 fl oz round bottles** (`19×8×1 = 152` on shelf); **`5625306`–`5625310`+** (`RPRO 33742–33746`, starting with `5625306` Lemon Parsley Hand Soap 12oz) are the **12 fl oz slim/oval reformulation** (`22×8×1 = 176`, `+15.8%` shelf capacity).
- **`65FFSS`:** Structured Form + Scent (`SS` consistent across forms: `01`=Honey Vanilla, `02`=Fresh Linen, `04`=Balsam Woods, `05`=Tarragon & Basil, `07`=Shoreline, `08`=Sea Salt Mist, `10`=Cashmere, `28`=Jasmine Berry, `31`=Cardamom & Coriander):
  - `6501xx`: Hand Soap (`SND650101`, `SND650104`)
  - `6515xx`: Bowl (`3/case`) · `6516xx`: Medium Apothecary Jar (`3/case`)
  - `6590xx`: Match Cloches (`2`/`4` per case) & Match Tubes (`48/case`)

---

## 3. Michel Design Works (`8FFSSS[B]`, `RMMxxxxx`, `RMGxxxxx`)

### 3.1. Complete 37-Prefix `8FF` Form & Case-Pack Table
Digits 1–3 (`8FF`) encode **product form**; digits 4–6 (`SSS`) encode **scent/collection** (83 distinct codes consistent across up to 29 forms, e.g., `008`=Lemon Basil, `189`=Beach, `352`=Ocean Tide, `361`=Christmas Bouquet, `362`=White Spruce, `397`=Moss & Oak, `445`=Peace on Earth; Peppermint migrated `347`→`463`). Optional trailing **`B`** (never `.0B` on slips) denotes an edition variant (`807/814/817` napkins for `332B/382B/385B/386B`; `810361B` Poinsettia Bouquet Towel at `12/case`).

| Prefix | Form | Pack | Prefix | Form | Pack | Prefix | Form | Pack |
| :---: | :--- | :-: | :---: | :--- | :-: | :---: | :--- | :-: |
| `801` | Foaming Hand Soap | `3` | `823` | Reed Diffuser | `4` | `856` | Hand & Body Lotion | `4` |
| `802` | Large Soap Bar | `3` *(6)* | `824` | Placemats | `3` | `857` | Soap Gift Set | `4` |
| `806` | Holiday Edition Candle | `4` | `828` | Melamine Canape Plates (S/4) | `2` | `858` | Medium Bath Soap Bar | `6` |
| `807` | Hostess Napkin | `6` | `829` | Votive Gift Set | `4` | `859` | 14oz Decor Candle | `4` |
| `808` | Room Spray *(legacy `3` / new `6`)* | `3`/`6` | `830` | Kitchen Towel Set of 2 | `3` | `860` | Foaming Soap (New Line) | `6` |
| `809` | Foaming Soap & Napkin Set | `6` | `831` | Candle Jar with Lid | `4` | `863` | Melamine Accent Tray | `2` |
| `810` | Kitchen Towel *(`810361B` = `12`)* | `3`/`12` | `835` | Cotton Square Tablecloth | `2` | `864` | Melamine Cookie Tray | `2` |
| `811` | Apron | `2` | `837` | Large Tumbler Candle | `3` | `874` | Melamine Oval Platter | `2` |
| `813` | Hand Cream 1 fl oz | `6` | `838` | Hand Cream 2.5 fl oz | `6` | `876` | Mini Foaming Soap | `6` |
| `814` | Cocktail Napkin | `6` | `839` | Child's Apron | `2` | `879` | Foaming Soap Refill | `4` |
| `816` | 4.5 oz. Boxed Soap | `6` | `840` | Cotton Table Runner | `2` | `880` | Medium Tumbler Candle | `3` |
| `817` | **Luncheon Napkin** *(highest vol.)* | `6` | `841` | Handcare Gift Set | `6` | `881` | Table Napkins (S/4) | `2` |
| `818` | Rect Glass Soap Dish | `3` | `843` | Potholder | `3` | `882` | Square Amber Candle | `4` |
| `819` | Hostess / Mini Soap Gift Set | `3`/`6` | `846` | Hand Care Caddy | `2` | `884` | Wood Tray | `2` |
| | | | `849` | Travel Candle | `6` | `885` | Hand & Body Care Set | `4` |
| | | | `850` | Vigne Candle | `4` | | | |

### 3.2. `RMMxxxxx` & `RMGxxxxx` Bulk Master Packs
- **`RM` = Raw Material (`NONSALE`):** In SWK's ERP (`2026 Holiday.xlsx`), both `RMM` and `RMG` carry `DIV/DEPT/CLASS/SUBCLASS = NONSALE` (`ISC = D1` or `DX`). They are unboxed raw-material assembly components liquidated at Kittery in bulk.
- **`RMMxxxxx` (`23` SKUs):** Bulk unboxed MDW Large Bath Soap Bars (`MDW Bar-...`) shipping at **`66/case`** (rarely `135/case`). Coexists alongside retail `802`/`816`/`858` (`3–6/case`).
- **`RMGxxxxx` (`10` SKUs):** Bulk MDW Hand Creams shipping at **`125/case`** (`2.5 oz`) and **`336/case`** (`1 oz`, often loose `"-"` or `1` master case). Coexists alongside retail `813`/`838` (`6/case`).

---

## 4. Channel Suffixes, Store Supplies & Description Tokens

- **Channel Suffixes:** `AZ1` (Amazon 1P single, e.g., `141131AZ1`), `AZ2` (Amazon 2pk, e.g., `101323AZ2`, blank RPRO), `S` (`553927S` Sample Tortilla Chip).
- **Description Tokens:** Brand tags (`MDW`, `UA`, `VC`, `TF`, `SWK`, `VCC`, `LSF`, `SWH`, `GTC`, `AH`, `LLB`), partner/channel tags (`Macy's`, `TJ`, `Amazon`, `HyVee`, `CNDN`, `Target`, `BJ's`, `Sam's Club`, `CS12`), and quality tags (`Imp`, `VC IMP`, `Imperfect`, `Snd`, `MDW Snd`, `VC SND`; note `SND1915xx`/`SND5411xx` Holiday Bouquet sets omit `"Snd"` in `desc`).
- **Store Supplies (Blank RPRO, Separate from Merchandise):**
  - `PKL*`: Labels & Price Tickets (`PKL01479` = `13,560/case` price tickets; `PKL00302` closure labels; `PKL00647` round sale stickers).
  - `PKM*`: Bubble wrap (`PKM00001`), peanuts (`PKM00011`), clear tape (`PKM00015`).
  - `PKS*`: Branded shippers & corrugate boxes (`PKS00139–149`).
  - `PKC*` (Cello bags), `PKG*` (Ornament boxes), `PKT*` (Twist ties), `COL*` (Collateral cards), `GCARD2` (Gift cards), `577000` (Sampling cocktail napkins).
  - `SGM*`: 5-digit consumables (`SGM00039`–`00198`: red tape, 2oz cups, glassine bags, tissue, shred, shopper bags `200`/`250`/`case`, 1 gal jar) + **7-digit** display jars (`SGM5619291` 2 gal, `SGM5619294` 1/2 gal).
  - **`GIM*` (Mixed! Check Description):** Supplies (`GIM00219`/`347` ribbon, `GIM00531` honeycomb paper, `GIM00532` printed tissue), Fixture (`GIM00487` metal bookcase), **Retail Merchandise** (`GIM00528` Oval Blueberry Tin `RPRO 34945`; `GIM00533` MDW Peace on Earth Kitchen Towel `RPRO 33889`).

---

## 5. Purchase Order (`PO`), Sales Order (`SO`) & Carton (`LP`) Rules

### 5.1. Automated POS POs (`KIT` + 13 Digits)
Format: `<STORE:3><MMDD:4><HHMM:4><SEQ:5>` (`MMDD` = `order_date`; `HHMM` = `06:28–10:17`; `SEQ` = monotonic chain-wide 5-digit counter, ~`6.8`/day). Always 1:1 with `SO`. Splits each morning into 4 deterministic replenishment streams:
1. **`OFFPRICE`** (`IMP*`/`SND*` across all brands) — immediately precedes `GIFT_MDW_VC` (`SEQ = N`).
2. **`GIFT_MDW_VC`** (`19`/`4`/`57`/`60`/`61`/`65`/`8`/`RMM`/`RMG` + `3719xx`/`210510` + 9 impulse `55xxxx` SKUs `553394/3396/3641/3643/3815/3816/4143/4422/4575` + `5625165`/`5625240`) — `SEQ = N+1`.
3. **`PANTRY_SWH`** (food `10`–`38`/`54`/`55` + legacy food `572877/573507/573933/573934` + 23 of 25 `5625xxx` soaps/refills).
4. **`SAMPLING_BULK`** (1–2 row POs immediately before `PANTRY_SWH` for `553009`, `553927S`, `573490`).

### 5.2. Named Operational PO Decoder (Heuristics — Always Verify Line Items)
| PO Prefix | Empirical Composition & Operational Role |
| :--- | :--- |
| `KITIMP*` | **100% `IMP*`** off-price orders (mostly food). |
| `KITEXTRAS*` / `EXTRA*` / `KITJAR*` / `KITSHOPPERS*` | **100% Store Supplies & Display Jars**. |
| `KITCANDLE*` | **100% Candles/Melts/Votives** across **MDW (`63%`), VC (`35%`), SWH (`2%`)** (`99.7%` FQ). |
| `KITCANDLESK2*` | **100% Village Candle Seconds/Imperfects** (`89%` `IMP`, `11%` `SND`/`4926xxxx`). |
| `*SK2*` (`KITPALSK2`, `KITSK2`, `KITSSLSK2`) | **100% `IMP`/`SND`** Warehouse 2 pool. |
| `KITSSL*` / `KITSSLPAL*` / `KITSSLSHIP*` / `KITPALLSSL*` | **Short Shelf Life** clearance (`99.6%` FQ base SKUs; `KITSSLSK2` = `SND`). |
| `KITPAL*` / `KITPALLET*` / `KITHALFPAL*` | Single/two-SKU bulk floor pallets (mix of FQ & `SND`, up to `1,980` units). |
| `KITHLFPAL*` | **100% HyVee Half-Pallet Displays** (`191613`, `191700`). |
| `KITSHIPPER*` / `KITCORNSHIP*` | **100% Pre-built Cardboard Shippers** (`3755xx`, `4180075`). |
| `KITMOCRA*` | **FDA MoCRA Compliance** — MDW foaming refills (`879xxx`), medium bars (`858xxx`), & `SND802362`. |
| `KITGIFT*` | Dedicated `19xxxx` gift basket/set drops (plus occasional food items). |
| `KITADD*` | Store-placed special addendums (FQ). |
| `KITSND*` / `KITSNDPALLET*` | **100% `SND*`** drops. |
| `KITMDWCRM*` / `KITHNDCRM*` / `KITMDWADD*` | Bulk MDW Hand Cream (`RMG*`) drops. |
| `KITSAMPLE*` / `KITADDSAMPLING*` | In-store tasting supplies (`553009` crackers, `172423` mixers). |
| `KITBLKPRTY*` / `KITBLKFRI*` / `KITBRUNCH*` / `KITFLASH*` / `KITSUMMER*` / `KITTRIO*` / `KITAZBING*` / `KITCRAIG*` | Event, promo, or ad-hoc single-purpose orders. |
| `YOR*` | **Misrouted York Store** slips (`YOR` + 13d or `YOREXTRAS*`). |

### 5.3. Sales Orders (`SO`) & Multi-Carton (`LP`) Partitioning
- **`SO` (`A<7d>-<3d>`):** ERP-wide sequence advancing ~`1,385`/day. `-001` = standard release (96%); `-002`/`-003` = staged/split releases (almost exclusively named POs, median 4d lead time). Zero SOs span >1 PO; only 3 named POs (`KITEXTRAS*`, `KITJARS*`) spawned 2 SOs.
- **`LP` (`LP<10d>`):** WMS container ID advancing ~`593`/day. `155` POs split across `2–6` `LP`s by warehouse pick zone/fragility (e.g., dry goods & soaps separated from glass jars in `PANTRY_SWH`; `60/61/19/RMM` separated from `80/81` MDW soaps & napkins in `GIFT_MDW_VC`).

---

## 6. ERP Classification, Shelf-Life (`SL`) & Vendor Taxonomy

Extracted from SWK ERP workbooks (`2026 Holiday.xlsx` and feeder scripts):

### 6.1. Item Status Codes (`ISC` / `Z50004`) & Lifecycle (`ILC` / `Z50064`)
| `ISC` Code | Meaning | `update_if_then_b_from_feeder.py` Mapping |
| :---: | :--- | :--- |
| **`A1`** | Active core or seasonal SKU | *(No note)* |
| **`STZ`** | Sell-Through-to-Zero (no replenishment) | `Discontinued` |
| **`D1`** | Discontinuing / active markdown (e.g., `MD 34.99 12/02/26`) | `Discontinued` |
| **`DR1`** | Discontinuing Retail channel / markdown | *(Markdown retail)* |
| **`DX`** | Discontinued end-of-life | `Discontinued` |
| **`X1`** | Inactive / Excluded (e.g., `554818` Caramel Advent Calendar) | *(Excluded)* |

- **`ILC` (`Z50064`) Tags:** `CATEGORY` (core year-round), `SEAS-26FALL`, `SEAS-26FALLHOLIDAY`, `SEAS-26HOLIDAY`, `SEAS-27WINTER`, `EVENT-26THANKSGIVING`.

### 6.2. ERP Shelf Life (`SL` / `Z50097`) & Root-Cause Split (`IMP` vs. `SND` vs. `KITSSL`)
| Category (`DIV/DEPT/SUBCLASS`) | ERP `SL` (Days) | Operational Implication |
| :--- | :---: | :--- |
| Confections (`SWK/FOOD/CONFECTION`) | `126–600d` | Heavy `KITSSL*` clearance |
| Crackers (`CRACKER`) & Coffee (`VT COFFEE`) | `360d` | Heavy `KITSSL*` clearance (`5530`, `5531`) |
| Pancake Mix (`PANCAKE`), Break Mix (`BREAK MIX`) | `450–480d` | Top `KITSSL*` volume (`5511` = `4,458` units) |
| Dressings, Bottled Sauces, Dessert Toppings, Fruit Butters, Bread Mix | `540d` | Heavy `KITSSL*` clearance (`1411`, `2518`, `1311`, `1610`) |
| Jams, Mustards, Jar Spreads, Stonewall Home Soaps | `720d` | Rarely in `KITSSL*`; `1013` dominates `IMP*` instead |
| MDW Bar Soaps (`BAR SOAP`) | `900d` *(360d rare)* | `SND*` / `RMM*` bulk liquidation |
| MDW Foaming Soaps (`FOAMER`) & Sets | `1,080d` | `SND*` / `KITPAL*` / `KITMOCRA*` |
| Tillen Farms Pickled Veg | `730–1,440d` | `SND*` (`3001`) & `KITSSL*` (`3002`) |

- **Why `IMP*` ≠ `SND*`:** `IMP*` concentrates in **in-house York/Wells production lines** (`1013`, `1004`, `1113`, `2518`, `4160`/`4170`); `SND*` concentrates in **co-packer, overseas, packaging, or seasonal seconds** (`3001` TF, `801`/`802`/`838` MDW, `5625`/`6501` SWH, `3760`/`3761` UA, `1915`/`5411` Gifts, `1012` Reserve/Farmhouse).
- **Store-Level Defect & Eligibility Patterns:**
  - **Imperfects (`IMP*`):** Virtually always **SWK food** (plus `VC` candles in `IMP4xxxx`). **~85–90%** of food imperfects are **label defects** (askew label, or label covering the etched Stonewall Kitchen logo on the jar); **"softer than standard"** is the next most common cause; rarer causes include missing ingredients or discoloration.
  - **Seconds (`SND*`):** Can be any **food or home-keeping item** (e.g., soaps, TF pickled veg, MDW, SWH, gift sets).
  - **Hard Goods (non-MDW):** Virtually **never** `IMP` or `SND` (e.g., fish flashlights, cutting boards, plates). When discounted, they simply go on sale and are retagged with the new price. Most scan normally and only need register/container tags if unbarcoded or not in a priced container.

### 6.3. Key Manufacturing Co-Packers & Third-Party Vendors (`ZVN`)
| Vendor (`ZVN`) | Brand / Line | Notes |
| :--- | :--- | :--- |
| **Stonewall Kitchen** / **Fulfillment Department** | Core SWK food & internal assembly | York kettles & in-house fulfillment |
| **Arton International Inc.** | MDW Foaming Hand Soaps (`801`) | `1,080d` SL |
| **Christina May Ltd** | MDW Bar Soaps (`802`/`858`/`RMM`) | `900d` SL |
| **Decoprint Druckerei GmbH** | MDW Paper Napkins (`807`/`814`/`817`) | Printed paper goods |
| **PARTNERS, a tasteful choice co** | SWK Crackers (`5530`/`5531`/`5545`) | `360d` SL |
| **Sweet Grass Farm** | Stonewall Home Soaps/Lotions (`5625`/`6501`) | `720d` SL |
| **Lamarca & Sons Baking Co** / **Balfour Farm, LLC** | `5547xx` Fresh Bakery & Cheese | York Flagship permanent charcuterie resale |
| **Creative Co-op**, **Kikkerland**, **Danica (Now Designs)**, **K & K Interiors**, **Old World Christmas**, **Certified International**, **Solar Eclipse** | `60xxxx` / `61xxxx` Home, Tabletop & Gift | Third-party retail buys (return `404` on SFCC/Shopify) |
