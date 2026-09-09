# Multi-Supplier Aggregation

A core strength of SmartParts is its ability to aggregate component data from multiple distributors simultaneously. Rather than forcing you to choose between Mouser or DigiKey, SmartParts queries all enabled distributors in parallel, merges their data, and links all available supplier records to your InvenTree component.

---

## Supported Distributors

| Distributor | API Service | Authentication | Key Data Provided |
|---|---|---|---|
| **Mouser Electronics** | Search API v2 | API Key | Deep parametric data, compliance links, stock, tiered pricing. |
| **DigiKey** | API v4 | OAuth2 Client Credentials | High-accuracy technical specs, detailed package info, datasheets. |
| **LCSC Electronics** | Catalog Search API | Public | Economical Asian supply chain pricing, basic parameters, direct SKU. |
| **element14 / Farnell / Newark** | Product Search REST API | API Key | Regional European/US/APAC stock, localized storefront pricing. |
| **TME** | REST API v2.0 | OAuth2 Bearer / HMAC | European warehouse inventory, multi-currency price breaks, PDF links. |

---

## The Merging Pipeline

When you query an MPN, the **Data Merger** (`services/data_merger.py`) synthesizes responses according to the configured `API_PRIORITY`:

```mermaid
graph TD
    A[MPN Search Query] --> B[Mouser Client]
    A --> C[DigiKey Client]
    A --> D[LCSC Client]
    A --> E[element14 Client]
    A --> F[TME Client]
    
    B --> G[Data Merger Engine]
    C --> G
    D --> G
    E --> G
    F --> G
    
    G --> H[Priority Resolution: First Non-Empty Wins]
    G --> I[Parameter Set Union & Normalization]
    G --> J[Supplier Card & Price Break Collection]
    
    H --> K[Unified PartData Record]
    I --> K
    J --> K
```

### 1. Field-Level Resolution (First Non-Empty Wins)
For core metadata fields, the highest-priority distributor with a valid, non-empty value provides the data:
* `mpn` & `manufacturer`
* `description` & `name`
* `category` & `subcategory`
* `datasheet_url` & `image_url`
* `package`

If your priority is `mouser,digikey,lcsc` and Mouser provides an image but lacks a datasheet, SmartParts takes Mouser's image and automatically falls back to DigiKey's datasheet!

### 2. Technical Parameter Union
Parameters from all responding distributors are combined. If Mouser provides *Operating Temperature* and DigiKey provides *Drain-to-Source Breakdown Voltage*, both are included in the unified parameter list.

### 3. Price Breaks and Stock Preservation
Price breaks and stock levels are never averaged or discarded. They are preserved per supplier and attached as individual cards:
* Each supplier card retains its distinct currency, minimum order quantity, order multiples, and volume price tiers.

---

## InvenTree Model Representation

When SmartParts persists the component to InvenTree, it generates a complete relational structure:

```
[InvenTree Part: "STM32F103C8T6"]
   ├── [ManufacturerPart: "STMicroelectronics" / MPN: "STM32F103C8T6"]
   │      ├── [SupplierPart: Mouser / SKU: "511-STM32F103C8T6"]
   │      │      └── [PriceBreaks: 1+: €3.40, 10+: €3.10, 100+: €2.80]
   │      ├── [SupplierPart: DigiKey / SKU: "497-11534-ND"]
   │      │      └── [PriceBreaks: 1+: $3.65, 25+: $3.25, 100+: $2.95]
   │      └── [SupplierPart: LCSC / SKU: "C8734"]
   │             └── [PriceBreaks: 1+: $2.10, 50+: $1.85]
   └── [PartParameters]
          ├── Resistance: 10 kΩ
          ├── Tolerance: 1 %
          └── Power: 125 mW
```

> 📸 **TODO (Screenshot):** [InvenTree Part Detail page displaying multiple linked SupplierPart records and price break tables.]

---

## Resilient Supplier SKU Handling

Distributors occasionally return a confirmed part match where the internal supplier SKU is absent from the immediate search payload.

SmartParts applies an automated fallback:
```python
supplier_sku = result.supplier_sku or result.mpn or "UNKNOWN-SKU"
```
This guarantees that supplier links and live distributor URLs are never dropped during ingestion.

> ✍️ **TODO (User Input):** [Document your procurement priority order (e.g. favoring DigiKey over Mouser for North American facilities, or Farnell for European sites).]

---

## Next Steps

* Configure your hardware barcode scanner in [Hardware Scanner Setup](Scanner-Setup).
* Review error handling and logs in [Troubleshooting & Diagnostic Tools](Troubleshooting).
