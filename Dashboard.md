# The SmartParts Dashboard

The **SmartParts Dashboard** is the primary interactive web interface for component lookup, live preview, data editing, and part creation in InvenTree.

Accessible at:
```
https://<your-inventree-url>/plugin/smartparts/
```
Or directly from the InvenTree navigation sidebar under **Plugin provided** &rarr; **SmartParts**.

---

## Overview & Search Interface

The dashboard combines high-speed multi-distributor API querying with real-time barcode listening.
<img width=80% height=80% alt="image" src="https://github.com/user-attachments/assets/62832866-6474-417a-8176-ead034be45df" />

### Initiating a Search

You can search for components in two ways:

1. **Manual Entry:** Type or paste a Manufacturer Part Number (MPN) into the search input and press `Enter` or click **Search**.
2. **Barcode Scanner (USB HID):** Scan a physical 2D DataMatrix barcode (found on distributor bags and cut-tape reels). SmartParts intercepts the scan, parses the embedded MPN, quantity, batch, and supplier SKU, and automatically fires the search query.

---

## The Component Live Editor

Once distributors return results, SmartParts merges the highest-confidence data and opens the **Live Component Editor**.

<img width=80% height=80% alt="Editing" src="https://github.com/user-attachments/assets/fbe0b652-164a-473f-8753-6d5b64043f88" />

### 1. Core Part Information
* **Part Name & MPN:** Pre-filled with the exact MPN.
* **Manufacturer:** Extracted and linked to InvenTree's manufacturer company database.
* **Description:** Unified component description cleaned of redundant distributor prefixes.
* **Component Image & Datasheet:** Downloaded directly from the primary supplier API.

---

## Category Matching & Non-Structural Constraints

SmartParts evaluates the distributor category against your InvenTree category tree:

### Multi-Signal Fuzzy Matching
The engine scores candidate categories using token overlap, leaf node bias, synonym expansion, and prefix bonuses. The best-matching category and confidence score (e.g. `Score: 92% (ICs > Microcontrollers)`) are pre-selected.

### Non-Structural Category Constraints
In InvenTree, categories designated as **Structural** serve exclusively as group headers (folders) and **cannot hold parts**:
* **Visual Gating:** In the category dropdown, structural categories are rendered as disabled header items:
  ```html
  <option disabled title="Structural category – cannot hold parts">📁 Integrated Circuits (Group)</option>
  ```
* **Auto-Descent:** If the fuzzy engine matches a structural category, it automatically attempts to descend to the highest-scoring non-structural leaf child.
* **Pre-Flight Safety:** If a structural category is somehow selected, an alert banner warns the operator, and the part creation pipeline rejects the save to prevent orphaned database records.

<img width=40% height=40% alt="image" src="https://github.com/user-attachments/assets/8ab7e497-f2a3-4962-bfcb-c11e02c11b32" />

---

## Category-First Parameter Gating

SmartParts implements dynamic, category-first parameter gating:

1. **Dynamic Template Fetching:** When you select or change a category, the interface immediately calls `POST api/category/parameters/`.
2. **Whitelist Alignment:** SmartParts fetches all `ParameterTemplate` definitions registered for the selected category and all its ancestor categories.
3. **Automatic Filtering:**
   * **Accepted Parameters:** Supplier parameters matching category templates are retained and displayed in the table.
   * **Dropped Parameters:** Parameters outside the category whitelist are filtered out and summarized in an informational badge:
     ```text
     [Filter] 4 parameter(s) excluded by category filter: RohsStatus, FactoryPackQuantity, MoistureSensitivity
     ```
4. **Preserving Operator Inputs:** Any parameters manually added by the operator (tagged `MANUAL`) or pre-existing database attributes are preserved across category changes.

---

## Multi-Supplier Cards & Pricing Tiers

Beneath the parameter table, SmartParts renders dedicated **Supplier Cards** for every distributor that confirmed stock:

* **Mouser, DigiKey, LCSC, Element14, TME:** Each card displays:
  * Supplier Part Number (SKU)
  * Stock on hand
  * Quantity price breaks (e.g. 1+, 10+, 100+, 1000+)
  * Direct clickable link to the distributor product page

When the part is created, InvenTree automatically generates a linked `SupplierPart` record for each card.

---

## Stock Creation & Label Printing Options

Before completing the import, you can optionally receive physical stock immediately:

* **Initial Stock Quantity:** Set the received quantity (pre-populated if scanned from a DataMatrix barcode).
* **Location:** Choose the InvenTree storage location (bin/shelf).
* **Batch / Lot Code:** Record the manufacturer lot code or date code.
* **Print Label:** Automatically trigger a barcode label print job to your configured label printer plugin upon creation.

<img width=70% height=70% alt="image" src="https://github.com/user-attachments/assets/8ccaaf68-8759-4f0d-8d75-249d44c2501e" />

---

## Next Steps

* Discover how the kiosk mode streamlines warehouse scanning in [The PureScan Terminal](PureScan-Terminal).
* Learn how the UI highlights field changes in [Understanding the Edit-Tracker](Edit-Tracking).
