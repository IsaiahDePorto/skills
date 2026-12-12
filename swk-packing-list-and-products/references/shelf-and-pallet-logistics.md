# Physical Shelf, Container Mold & Pallet Logistics

Empirically verified physical dimensions, jar-mold mappings, shelf capacities, and GMA pallet `Ti × Hi` benchmarks for **Kittery Store (`000004` / `KIT`)**.

---

## 1. Retail Rack Hardware: Uline `H-1751-72`

- **Model:** **Uline `H-1751-72`** Black Powder-Coated Wire Shelving Starter Unit (NSF certified), customized with **6 shelves** (`+2` extra `H-3188BL` `60" × 24"` shelves), leveling feet, clear plastic shelf liners, and front wire label holders.
- **Dimensions:**
  - **Nominal:** `60" W × 24" D × 72" H` (`1"` adjustment grooves along posts).
  - **Actual Outside:** `59.75" W × 23.75" D`.
  - **Clear Between Corner Posts:** `57.0" W × 21.0" D` (`-2.75"` due to corner post collars; open front/back edges retain full `23.75"` depth).
  - **Effective Packing Surface:** **`~58.5" L × 23.75" D`** (`L/D ≈ 2.46`).
  - **Vertical Bay Clearance:** `~11.5"–12.2"` clear between shelves (`12"–13"` post pitch). Containers **`≤ ~5.7"` tall double-stack (`×2`)**; containers **`≥ ~6.3"` tall single-stack (`×1`)**.
- **Load Capacity:** **`650 lbs` per shelf** evenly distributed (`4,800 lbs` max starter unit; `3,000 lbs` max add-on unit). **Never** install casters on loaded glass-jar racks (`1,000 lb` caster limit).
  - Typical full-shelf glass loads: `304` 12oz jams ≈ `390 lbs`; `252` 18–20oz salsas ≈ `465 lbs`; `500` 8oz pestos ≈ `475 lbs`.

---

## 2. GMA `48" × 40"` Pallet Layer Patterns & Shelf Conversion Laws

- **16-Box Cross-Stacked Pattern (`90.0%` area):** Used when 12-pack outer box slightly exceeds `9.0" × 12.0"` (e.g., `12 oz` jam `3×4` box ≈ `9.20" × 12.15"`). Leaves a `3" × 9"` interior gap; `180°` alternating rotation locks seams.
- **17-Box Perimeter-Flush Pattern (`95.6%` area):** Used when 12-pack outer box is **`≤ 9.0" × 12.0"`** (e.g., `10.25 oz` aioli `3×4` box ≈ `8.90" × 11.75"`, `d ≤ 2.88"`). Leaves a `4" × 12"` interior void + `1"` interior seam; `180°` alternating rotation.
- **Universal Shelf-to-Pallet Conversion Law:**
  - **Double-stacked (`×2`) shelf SKUs:** **`1 open pallet layer ≈ 0.64 black shelves`** (`0.60–0.67`; **3 pallet layers ≈ 2 shelves**; **1 full pallet ≈ 5–6 shelves**).
  - **Single-stacked (`×1`) shelf SKUs:** **`1 open pallet layer ≈ 1.20–1.30 black shelves`** (`30oz` jam = `1.01`; **1 full pallet ≈ 6–7 shelves**).
- **The Density Effect (`1013` vs. `1113`):** Both carry `YY = 13` (glass mold volume class), but `1113` aioli (`10.25–10.5 oz`) is `~30%` less dense than `1013` jam (`12–13 oz`) and uses a `~0.09"` slimmer jar (`2.86"` vs. `2.95"`), crossing the `9.0"×12.0"` pallet boundary (`16 → 17` boxes/layer).

---

## 3. Standardized Container Mold, Shelf & Pallet Reference (`M01–M23`)

*(Bold pallet values = empirically observed in `Past JSON` or shelf sheets; italicized = geometrically inferred.)*

| Mold | Container Class | SKU Prefixes | Pack | Shelf (`L×D×H`) | Shelf Total | Unit Size | Layer (`Ti`) | Units/Layer | Full Pallet (`Ti×Hi` cs / u) |
| :-: | :--- | :--- | :-: | :---: | :-: | :---: | :-: | :-: | :---: |
| **M01** | 12 oz Classic Jam | `1013`, `1012` (11.5–13oz), `1014`, `1312` | `12` | `19×8×2` | **304** | `2.95" Ø` | **16** | **192** | **144** (`16×9`) / **1,728** |
| **M02** | 10.25–10.5 oz Aioli / Mayo | `1113`, `545209` | `12` | `20×8×2` | **320** | `2.86" Ø` | **17** | **204** | *153* (`17×9`) / *1,836* *(obs 125)* |
| **M03** | 8 oz Chutney / Mustard / Spread / Dip | `1208`, `1308`, `1508`, `1808`, `1008` | `12` | `21×8×2` | **336** | `2.72" Ø` | *18* | *216* | *180* (`18×10`) / *2,160* |
| **M04** | 8 oz Slim Pesto (Artichoke / Basil) | `573933`, `573934` | `12` | *25×10×2* | *500* *(500–520)* | `2.27" Ø` | *25* | *300* | *225* (`25×9`) / *2,700* |
| **M05** | 12 oz Dessert Sauce / Curd / Butter | `1610` | `12` | `18×7×2` | **252** | `3.16" Ø` | *14* | *168* | *126* (`14×9`) / *1,512* |
| **M06** | 16–20 oz Salsa / Farmhouse Jam | `2616`, `1012` (18.5–19.75oz), `543069` | `6` | `18×7×2` | **252** | `3.16" Ø` | **28** | **168** | **224** (`28×8`) / **1,344** |
| **M07** | 17.75–18.5 oz Pasta / Simmering Sauce | `2518` *(excl. `251844–46`)* | `6` | `19×7×1` | **133** | `3.03" Ø` | *30* | *180* | *180* (`30×6`) / *1,080* |
| **M08** | 29–30.5 oz Club Jam | `543043`, `543096`, `543098–99` | `6` | `17×7×1` | **119** | `3.33" Ø` | **20** | **120** | **120** (`20×6`) / **720** |
| **M09** | 11 fl oz Dressing / Grille Sauce | `1411`, `1311`, `545203`, `547007` | `6` | `24×9×1` | **216** | `2.41" Ø` | **44** *(22 half)* | **264** | **220** (`44×5`; **110** half) / **1,320** |
| **M10** | 24 fl oz Cocktail Mixer | `1724` | `6` | `17×6×1` | **102** | `3.42" Ø` | **20** | **120** | **100** (`20×5`) / **600** |
| **M11** | 16 oz Pancake / Waffle Mix Can | `551109/11–12/15/20/30`, `552692`, `553315` | `12` | `14×5×2` | **140** | `4.07" Ø` | **10** *(open)* / **9** *(wh)* | **120** *(108 wh)* | **72** (`9×8`) / **864** |
| **M11b** | 33 oz Pancake / Waffle Mix Can | `551101`, `551114`, `551147`, `554210` | `6` | *11×4×1* | *44* | *~5.0" Ø* | **10** | **60** | **70** (`10×7`) / **420** |
| **M12** | 12 oz Tall Skinny TF (Olives / Veg) | `3003`, `300100–01/03–04/06` | `6` | `21×8×1` | **168** | `2.72" Ø` | *36* | *216* | *216* (`36×6`) / *1,296* |
| **M13** | 12.3 oz TF Pickled Baby Cucumbers | `300107`, `300115` | `6` | `20×8×2` | **320** | `2.86" Ø` | **34** | **204** | **272** (`34×8`) / **1,632** |
| **M14** | 10–13.5 oz Short TF (Cherries / Peels) | `300201–02`, `300204–07` | `6` | `22×9×2` | **396** | `2.59" Ø` | *38* | *228* | *342* (`38×9`) / *2,052* |
| **M15** | 18.3 oz TF Wide Jar (Martini / Antipasto) | `300110–12` | `6` | `16×6×2` | **192** | `3.55" Ø` | *21* | *126* | *168* (`21×8`) / *1,008* |
| **M16** | 8 fl oz TF Tall Skinny Liquid Syrup | `300801`, `300802` | `6` | `26×10×1` | **260** | `2.21" Ø` | *56* | *336* | *280* (`56×5`) / *1,680* |
| **M17** | 16.9 fl oz SWH Soap / Lotion (Legacy) | `5625012–5625301`, `6501` | `6` *(12 dish SND)* | `19×8×1` | **152** | `2.95" Ø` | *30* | *180* | **139** *(obs `SND650104`)* / **834** |
| **M18** | 12 fl oz SWH Soap / Lotion (New Line) | `5625306–5625310+` | `6` | `22×8×1` | **176** | `2.66×2.95"` | *36* | *216* | *216* (`36×6`) / *1,296* |
| **M19** | 17.8 fl oz MDW Foaming Hand Soap | `801` (`3/cs`), `860` (`6/cs`) | `3` | `18×9×1` | **162** | `3.25×2.64"` | **64** | **192** | **384** (`64×6`; **192** half) / **1,152** |
| **M20** | SWK Baking Mix Boxes (Standing) | `5523`, `5525`, `552645`, `553311`, `554212` | `6` | `15×6×1` | **90** | `3.90×3.97"` | — | — | — |
| **M21** | SWK Cracker Boxes | `5530` *(excl. `553009`)*, `553189/98–99`, `554561` | `6` | `12×9×1` | **108** | `4.88×2.64"` | **25** | **150** | **125** (`25×5`) / **750** |
| **M22** | Montebello 1 lb Bagged Pasta | `3216` | `12` | `12×8×1` | **96** | `4.88×2.98"` | — | — | — |
| **M23** | Urban Accents PDQ Display Boxes | `3702`, `3703` (`6 pouches/box`) | `6` | `15×3×1` | **45 boxes** *(270 pouches)* | `3.90×7.93"` | — | — | — |

### 3.1. Additional Empirical Warehouse Full-Pallet Benchmarks
- `SND300113` (TF Stuffed Cherry Peppers 10.58oz, `6/cs`): **`330` cases (`1,980` u)**
- `251844`/`251846` (Bearnaise / Truffle Hollandaise 8.8oz, `6/cs`): **`200` cases (`1,200` u)**
- `4160064` (VC Med Dome, `3/cs`): **`198` cases (`594` u)**
- `327501` (Montebello Organic EVOO 25.4 fl oz, `12/cs`): **`72` cases (`864` u)**
- `SND5625011` / `SND5625167` (SWH Dish Soap, `12/cs` in SND): **`63` cases (`756` u)** each (`126` combined on `KITPAL2090426`)
- `543113` / `543114` (Sam's Club Jam Trees, `8/cs`): **`48` cases (`384` u)**
- `553927` (Yellow Tortilla Chips, `12/cs`): **`30` cases (`360` u)**

> **Floor Pallet Rule:** Pallets placed on the sales floor **always** hold sale items (IMP, SND, SSL, or overstock) and must display the upper-management `SALE` sign format — see [store-floor-merchandising-and-pos.md](store-floor-merchandising-and-pos.md#4-floor-pallets--mandatory-pallet-signage).
