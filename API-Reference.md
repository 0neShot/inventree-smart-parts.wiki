# REST API Reference

SmartParts exposes a token-authenticated REST API for programmatic component lookup, diagnostic inspection, and automated ingestion under:

```
/plugin/smartparts/api/
```

This interface enables external scripts, warehouse automation systems, CAD tools, and CI/CD pipelines to query distributors and ingest components directly into InvenTree without using a browser.

---

## Authentication

All SmartParts API endpoints require valid authentication via one of two methods:

### 1. InvenTree API Token (Recommended)
Generate an API token in InvenTree under **User Profile > API Tokens**. For automated systems, use a dedicated service user account with `part.view_part` and `part.add_part` permissions.

Pass the token in the `Authorization` HTTP header on all requests:
```http
Authorization: Token 0123456789abcdef0123456789abcdef01234567
```

> 🔑 **TODO (Configuration):** [Enter your InvenTree API Token and production domain URL.]

### 2. Active Browser Session
Django session authentication (cookie-based) is accepted, so calls made from client-side extensions or scripts sharing a browser session work seamlessly.

---

## 📡 Endpoints

### 1. Single-Shot Import Endpoint
**Path:** `POST /plugin/smartparts/api/v1/import/`  
**CSRF:** Exempt (`@csrf_exempt`)  
**Permission:** `part.view_part` (lookup/preview), `part.add_part` (when `auto_create=True` and `dry_run=False`)

Performs distributor lookups, merges results, executes fuzzy category mapping, detects duplicates, and optionally creates the part in InvenTree in a single atomic call.

#### Request Headers
```http
Content-Type: application/json
Authorization: Token <your-inventree-token>
```

#### Request Body Parameters

| Field | Type | Default | Description |
|---|---|---|---|
| `mpn` | `string` | **required** | Manufacturer Part Number to look up. |
| `auto_create` | `bool` | `false` | Set `true` to persist the part, manufacturer, and supplier links in InvenTree. |
| `dry_run` | `bool` | `false` | When `true`, forces no database writes regardless of `auto_create`. |
| `update_existing` | `bool \| null` | `null` | `null` = follow plugin's `DUPLICATE_ACTION` setting; `true` = update existing part; `false` = skip. |
| `full_response` | `bool` | `false` | When `true`, includes full merged `PartData`, per-source raw payloads, and normalized parameters. |

#### Concise Response (`auto_create=false` or `dry_run=true`)
```json
{
  "mpn": "STM32F103C8T6",
  "found": true,
  "manufacturer": "STMicroelectronics",
  "description": "IC MCU 32BIT 64KB FLASH 48LQFP",
  "category_suggestion": {
    "id": 12,
    "path": "ICs > Microcontrollers",
    "score": 91.5,
    "distributor_category": "Microcontrollers - MCU"
  },
  "duplicate": {
    "is_duplicate": false
  },
  "sources_queried": ["mouser", "digikey", "lcsc"],
  "sources_found": ["mouser", "lcsc"],
  "dry_run": true,
  "auto_create": false,
  "created": false,
  "action": null,
  "part_id": null,
  "part_name": null,
  "dropped_parameters": [
    { "supplier_key": "RohsStatus", "value": "ROHS3 Compliant", "reason": "not_in_category_templates" }
  ],
  "message": "",
  "errors": []
}
```

#### Full Response Fields (`full_response=true`)
When `full_response=true`, the following dictionary objects are added to the JSON root:
* `merged`: Full merged `PartData` dictionary.
* `sources`: Per-distributor raw dictionaries (`{"mouser": {...}, "digikey": null, ...}`).
* `parameters`: List of whitelisted, normalized technical parameters.
* `supplier_data`: Aggregated supplier cards, stock, and price break arrays.
* `dropped_parameters`: Audit list of all parameters filtered out by `LIMIT_PARAMETERS_TO_CATEGORY`.

---

### 2. Raw Distributor Diagnostic Endpoint
**Path:** `POST /plugin/smartparts/api/v1/raw-lookup/`  
*(Also referenced conceptually as `api/distributors/raw/`)*  
**Permission:** `part.view_part`

Queries all enabled distributors and returns raw, unmerged JSON responses per distributor. Bypasses category mapping, deduplication, and parameter normalization.

#### Request Body
```json
{
  "mpn": "STM32F103C8T6"
}
```

#### Response Structure
```json
{
  "mpn": "STM32F103C8T6",
  "sources": {
    "mouser": { "mpn": "STM32F103C8T6", "stock_available": 4320, "description": "..." },
    "digikey": { "error": "disabled" },
    "lcsc": { "mpn": "STM32F103C8T6", "supplier_sku": "C8734" },
    "element14": { "error": "disabled" },
    "tme": null
  },
  "queried_at": "2026-09-08T11:00:00Z"
}
```
* Note: All 5 known distributor tokens are always present. Disabled sources return `{"error": "disabled"}`.

---

### 3. Category Parameter Whitelist Endpoint
**Path:** `GET /plugin/smartparts/api/category/parameters/?category_id=<id>`  
**Path:** `POST /plugin/smartparts/api/category/parameters/`  
**Permission:** `part.view_part`

Returns the parameter templates defined for a category hierarchy (with ancestor inheritance and child-over-parent precedence) and optionally tests a list of candidate attributes against that whitelist.

#### Request Body (POST)
```json
{
  "category_id": 12,
  "attributes": [
    { "name": "Resistance", "value": "10k" },
    { "name": "Factory Packaging", "value": "Tape & Reel" }
  ]
}
```

#### Response
```json
{
  "category_id": 12,
  "category_path": "Passives > Resistors",
  "structural": false,
  "templates": [
    { "name": "Resistance", "units": "Ω" },
    { "name": "Tolerance", "units": "%" }
  ],
  "accepted_parameters": [
    { "name": "Resistance", "value": "10", "unit": "kΩ" }
  ],
  "dropped_parameters": [
    { "supplier_key": "Factory Packaging", "value": "Tape & Reel", "reason": "not_in_category_templates" }
  ]
}
```

---

## 💻 Code Examples

### cURL: Dry-Run Inspection
```bash
curl -X POST https://inventree.example.com/plugin/smartparts/api/v1/import/ \
  -H "Authorization: Token your_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "mpn": "STM32F103C8T6",
    "dry_run": true,
    "full_response": true
  }'
```

### Python: Automated Ingestion Script
```python
import requests

BASE_URL = "https://inventree.example.com"
TOKEN = "your_token_here"
HEADERS = {
    "Authorization": f"Token {TOKEN}",
    "Content-Type": "application/json"
}

# 1. Preview component lookup
resp = requests.post(
    f"{BASE_URL}/plugin/smartparts/api/v1/import/",
    headers=HEADERS,
    json={"mpn": "STM32F103C8T6", "dry_run": True, "full_response": True}
)
resp.raise_for_status()
preview = resp.json()

if preview["found"]:
    print(f"Found: {preview['manufacturer']} - {preview['description']}")
    print(f"Suggested Category: {preview['category_suggestion']['path']}")

    # 2. Ingest part into database
    create_resp = requests.post(
        f"{BASE_URL}/plugin/smartparts/api/v1/import/",
        headers=HEADERS,
        json={"mpn": "STM32F103C8T6", "auto_create": True}
    )
    result = create_resp.json()
    if result.get("created"):
        print(f"Successfully created Part ID: {result['part_id']} ({result['part_name']})")
```

> ✍️ **TODO (User Input):** [Document internal scripts, ERP integrations, or automated receiving tools connecting to this REST API.]

---

## Next Steps

* Review parameter inheritance mechanics in [Parameter Engine & Normalization](Parameter-Engine).
* Review overall plugin data pipeline in [Architecture Overview](Architecture).
