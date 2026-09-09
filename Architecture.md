# Architecture Overview

SmartParts is built as a modular InvenTree plugin adhering to InvenTree's standard plugin architecture while introducing an enterprise-grade data ingestion pipeline.

---

## 🏛️ High-Level Architectural Pipeline

The component ingestion pipeline moves through five distinct, decoupled stages:

```mermaid
flowchart TD
    subgraph 1. Ingestion Triggers
        A1[Barcode Scan Keyboard Wedge]
        A2[Web Search Dashboard]
        A3[Batch Altium BOM Upload]
        A4[REST API v1 Client]
    end

    subgraph 2. Distributor Layer
        B1[Mouser API Client]
        B2[DigiKey API Client]
        B3[LCSC Client]
        B4[element14 Client]
        B5[TME Client]
    end

    subgraph 3. Synthesis & Normalization
        C1[Data Merger: Priority Order]
        C2[SI Unit Normalizer & Shorthand Parser]
        C3[Intelligent Category Matcher]
    end

    subgraph 4. Gating & Validation
        D1[Category Parameter Whitelist Gating]
        D2[Structural Category Guard]
        D3[Duplicate Detector]
    end

    subgraph 5. Database Persistence
        E1[InvenTree Part]
        E2[ManufacturerPart & Company]
        E3[SupplierPart & PriceBreaks]
        E4[PartParameters Whitelisted]
    end

    A1 & A2 & A3 & A4 --> B1 & B2 & B3 & B4 & B5
    B1 & B2 & B3 & B4 & B5 --> C1
    C1 --> C2
    C1 --> C3
    C2 & C3 --> D1
    C3 --> D2
    C1 --> D3
    D1 & D2 & D3 -->|transaction.atomic| E1 & E2 & E3 & E4
```

---

## 🔌 InvenTree Plugin Integration (`core.py`)

The core entry point is `SmartPartsPlugin`, which subclasses `InvenTreePlugin` and integrates four key mixins:

```python
class SmartPartsPlugin(UserInterfaceMixin, SettingsMixin, UrlsMixin, InvenTreePlugin):
    NAME = "SmartParts"
    SLUG = "smartparts"
    VERSION = "1.1.1"
```

1. **`UserInterfaceMixin`:**
   * Registers `smartparts-panel` on InvenTree Part and PartCategory detail pages.
   * Exposes `smartparts-dashboard-widget` for the InvenTree main dashboard.
2. **`SettingsMixin`:**
   * Exposes over 20 admin-configurable settings for distributor API credentials, fuzzy thresholds, duplicate rules, and parameter filtering.
3. **`UrlsMixin`:**
   * Mounts all frontend views (`/plugin/smartparts/`), kiosk terminal (`/purescan/`), batch processors (`/batch/`), and the machine-to-machine API (`/api/v1/`).

---

## ⚙️ Detailed Pipeline Stages

### Stage 1: Distributor Query Layer (`api_clients/`)
All distributor clients inherit from `BaseApiClient`:
* **Resilient Networking:** Employs `requests.Session` mounted with `urllib3.util.retry.Retry` with exponential backoff on HTTP 429, 500, 502, 503, and 504.
* **Rate Limiting:** Enforces `_min_request_interval` per client (e.g. 0.5s for official APIs, 1.0s for public endpoints) to avoid vendor rate-limiting bans.
* **Exchange Format:** Every client normalizes vendor responses into a standardized `PartData` dataclass.

---

### Stage 2: Data Merging (`services/data_merger.py`)
Combines multiple `PartData` objects into one:
* **Priority Rule:** Applies `API_PRIORITY` (default: `mouser,digikey,element14,tme,lcsc`). First non-empty value wins for core fields.
* **Multi-Datasheet Capture:** Captures all valid datasheet URLs across all responding distributors for fallback resilience.
* **Supplier Data Extraction:** Gathers price breaks, packaging, and stock levels into individual supplier cards.

---

### Stage 3: Category Matching (`services/category_mapper.py`)
Maps raw distributor category strings (e.g. *"Semiconductors > Integrated Circuits > Embedded - Microcontrollers"*) to your InvenTree category hierarchy:
* **Multi-Signal Scorer:** Computes score out of 100 based on Token Dice Overlap (70%), Leaf Node Specificity Bias (20%), and Prefix Bonus (10%).
* **Synonym Expansion:** Evaluates built-in synonyms and custom `CATEGORY_SYNONYMS`.
* **Structural Descent:** If the match lands on a structural group category, `_resolve_non_structural_child()` traverses down to find a valid non-structural leaf.

---

### Stage 4: Parameter Normalization & Whitelisting (`services/parameter_normalizer.py`)
Cleans and standardizes raw engineering parameters:
* **SI Prefix Conversion:** Converts `0.00001F` or `10uF` to canonical `10 µF`.
* **EE Shorthand Parser:** Converts `4k7` to `4.7 kΩ` and `2R2` to `2.2 Ω`.
* **Category Template Whitelist:** When `LIMIT_PARAMETERS_TO_CATEGORY` is enabled, queries `get_resolved_category_templates()`. Parameters outside the active category's inheritance tree are pruned and logged into an audit trail.

---

### Stage 5: Database Persistence (`services/part_creator.py`)
Persists the validated records inside a Django `transaction.atomic` block:
1. **Pre-flight Check:** Explicitly rejects assignment to structural categories.
2. **Part Record:** Creates the core InvenTree `Part`.
3. **Company Records:** Creates or links `ManufacturerPart` and `SupplierPart` records.
4. **Parameter Records:** Inserts accepted `PartParameter` records linked to their canonical templates.
5. **Image Ingestion:** Downloads component images into InvenTree's media root with browser User-Agent headers to prevent CDN hotlinking blocks.

> 📸 **TODO (Screenshot):** [System architecture diagram or infrastructure deployment map.]

---

## Next Steps

* Learn how to write custom API clients in [Adding a New Supplier API](Adding-Suppliers).
* Explore the external REST API endpoints in [REST API Reference](API-Reference).
