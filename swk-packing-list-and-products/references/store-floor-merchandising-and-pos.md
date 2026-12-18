# Store Floor Merchandising, Stories, Cheat Sheet & POS Marking

Operational reference for **Kittery Store (`000004` / `KIT`)** floor displays, seasonal stories, register cheat sheets, barcode marking (`Redline` vs. `Blackline`), and floor pallet signage.

---

## 1. Kittery Store Outlet Role & Floor Zoning

- **Outlet Purpose:** Kittery (`000004`) was built primarily to liquidate high volumes of **Michel Design Works (`MDW`)**, **Stonewall Kitchen (`SWK`)**, and **Village Candle (`VC`)** product *(though Village Candle volume has decreased significantly over the years)*.
- **Wall & Story Zoning:**
  - **Longest Wall:** **Sale wall** — **Sale stories (`(S)`)** are positioned near this wall. Generally everything on a Sale story is on sale.
  - **Shortest Wall (+ adjacent straight wall section):** **Full Price wall** — **Full Price stories (`(FP)`)** are typically on that side of the store and may run down the middle. Full Price stories are generally entirely full price, though they can occasionally include sale items.

---

## 2. Seasonal Stories & Story Lists

- **Physical Setup:** Seasonal displays built on store **tables** or **cubes/pedestals** (often topped with wooden crates), carrying themed signage (e.g., *Peppermint Lane*, *Friendsgiving*, *Coastal Breeze*, *Tastes of the Season*).
- **Cadence & Ownership:** Created by the **visual merchandising team** (standardized to a degree across stores) and rotated **several times a year** (Christmas, Spring, Summer, Fall, Winter, etc.).
- **Story List Format (Backroom / Receiving Reference):**
  - 4-column table headed by the highlighted **Story Name** (e.g., `Tastes of the Season`):
    - `SWK Item #` (`ITEM NO.`) | `Item` (Description) | `Retail Pro` (`RPRO`) | `Retail` (Price)
  - Customer-facing framed signs on the table/cube display the story name and item/price list (often alongside smaller sub-signs such as *Tea Towels*).

### 2.1. Sales Data Scope & FQ vs. SSL Aggregation
- **Stories-Only Coverage:** The store sales reports (e.g., `2026 Holiday (1).xlsx`) **only track items featured in seasonal stories**, which **excludes most items on the black racks, the Full Price wall, and floor pallets** (e.g., `0` `IMP*`/`SND*` SKUs in the 2026 Holiday workbook). Never treat story sales totals as total store sales.
- **No FQ vs. SSL Distinction for Shared SKUs:** In the sales workbooks, every SKU appears at most once (`Item` / `Rpro No` are 1:1, with `zcombined,quantity` and `zcombined,netsales` aggregated per SKU). Because **SSL** items without a dedicated sale SKU share the **exact same `Item` and `Rpro No`** as **First Quality (`FQ`)** units (differentiated only physically by a `Redline` across the barcode for manual Cheat Sheet price overrides at the register), **the sales data does NOT distinguish between FQ and SSL units of the same SKU** — both are combined into the same row's unit and net-sales totals.

---

## 3. Register Cheat Sheet & Barcode Marking (`Redline` vs. `Blackline`)

Because the same base SKU can exist on the floor at both full price and discounted/SSL pricing—or have a dedicated off-price SKU—Kittery uses two marker conventions and a register cheat sheet:

| Convention | Target Items | Physical Marking | Register / POS Behavior |
| :--- | :--- | :--- | :--- |
| **`Redline`** | **SSL** items that either **lack a dedicated sale SKU** or have a sale SKU whose price doesn't fit their current expiration window | **Red marker line** drawn across the original barcode | Item scans at its regular SKU, but the red line alerts the cashier to **check the Cheat Sheet** for the override price. *(Non-SSL units of the same SKU have no red mark and ring at scanned price.)* |
| **`Blackline`** (`BLACKLINE/TAG`) | Non-SSL off-price items (**Imperfects** and some **Seconds**) that **have dedicated sale SKUs** (`IMP*` / `SND*`) | **Black marker line** drawn across the original barcode (making it unscannable) + **printed Retail Pro tag** applied | Forces the cashier to scan the **printed Retail Pro tag** (which always prints with the **`RPRO` number**, barcode, and **price**). |

### 3.1. The Register Cheat Sheet
- **Format & Placement:** A **single-page** reference sheet kept **under each register**.
- **Columns:** `Item #` (**`RPRO` number**, 4–5 digits) | `Description` | `Price` (highlighting is used to draw attention; the ASM may also **handwrite** new items/prices at the very top rather than reprinting the whole sheet).
- **Unbarcoded / Impractical-to-Tag Barcode Strip:** The cheat sheet also carries **scannable `RPRO` barcode tags** (with `Compare at $...` and `SALE $...` / `$...`) for small, oddly shaped, or unbarcoded items kept in priced display containers rather than individually tagged (e.g., enameled spreaders, mini pumpkins, hand creams, ornaments, bag charms).
- **Hard Goods Tagging:** Most hard goods (`60xxxx`/`61xxxx`) scan normally and only need register/container tags if they arrive without barcodes or cannot be individually tagged (rarely, a hard good fails to scan).

### 3.2. SSL Escalation Threshold
- SSL pricing is set case-by-case by store/company management based on **exact expiration date** and **on-hand quantity**. As a floor rule of thumb, staff flag items expiring within the next **3–4 months** when stock levels are high.

### 3.3. Price-Ending Markdown Encoding (Last Cent Digit)
SWK retail prices directly encode whether an item is full price or on sale, and how many times it has been marked down, via the **second digit after the decimal point** (the pennies / ones-of-cents digit; the first digit after the decimal has no special meaning):
- **Ends in `0` or `5`** (e.g., `$15.50`, `$19.00`, `$12.95`, `$8.95`): **Full Price** (virtually always; exceptions are rare enough to ignore).
- **Ends in anything other than `0` or `5`:** **Sale / Marked-Down item**, stepping down by 1 cent per markdown starting at `9` (even when starting from a `.x5` full price like `$8.95`, the first markdown moves to a `.x9` ending):
  - **`9`** (e.g., `$6.49`, `$11.99`) → **1st markdown**
  - **`8`** (e.g., `$4.98`) → **2nd markdown**
  - **`7`** (e.g., `$3.97`) → **3rd markdown** *(uncommon to go past `7`)*
  - **`6`** (e.g., `$2.96`) → **4th markdown** *(rare; going past `6` virtually never happens)*

---

## 4. Floor Pallets & Mandatory Pallet Signage

- **Sale-Only Rule:** **Pallets on the floor always hold sale items** (spanning `IMP`, `SND`, `SSL`, and overstock).
- **Mandatory Sign Format (Upper-Management Standard):** All floor pallet signs follow this exact layout:
  1. **Top Red Banner:** `SALE` in bold white text
  2. **Item Name:** Product title, prefixed with **`IMP`** or **`SND`** if applicable (or an overstock/reason prefix)
  3. **Sale Reason (in parentheses):** e.g., `(softer than standard)`, `(overstock)`
  4. **Expiration Date:** `Enjoy by <Month Day, Year>` or `Enjoy by <Month Year>`
  5. **Sale Price (in red):** `SALE $X.XX`
  6. **Original Price (in parentheses):** `(compare at $Y.YY)`
- *(Operational note: Customers frequently ask what `IMP`/`SND` means and overlook the parenthetical reason, but the format is mandated by upper management.)*
