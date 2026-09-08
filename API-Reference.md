# REST API Reference

SmartParts exposes a token-authenticated REST API for programmatic access under:

```
/plugin/smartparts/api/v1/
```

This allows external scripts, CI pipelines, and warehouse automation tools to look up MPNs and optionally import parts into InvenTree without using the browser UI.

---

## Authentication

All API v1 endpoints require authentication. Two methods are supported:

### 1. InvenTree API Token (Recommended)

Obtain a token from InvenTree:

```bash
curl -X POST https://your-inventree.example.com/api/user/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "yourpassword"}'
```

Response:
```json
{ "token": "abc123yourtokenhere" }
```

Pass the token in the `Authorization` HTTP header on all subsequent requests:

```http
Authorization: Token abc123yourtokenhere
```

### 2. Active Browser Session

Standard Django session authentication (cookie-based) is also accepted, so existing web sessions continue to work seamlessly.

---

## Endpoints

### POST api/v1/import/

**Full path:** `POST /plugin/smartparts/api/v1/import/`

Single-shot MPN lookup and optional part ingestion. Queries all enabled distributor APIs, merges the results according to priority, runs category mapping and duplicate detection, and optionally creates the part in InvenTree — all in one call.

#### Request Headers

```http
Content-Type: application/json
Authorization: Token <your-token>
```

#### Request Body Parameters

| Field | Type | Default | Description |
|---|---|---|---|
| `mpn` | string | **required** | Manufacturer Part Number to look up |
| `auto_create` | boolean | `false` | Set `true` to persist the part in InvenTree |
| `dry_run` | boolean | `false` | If `true`, runs all lookup & mapping logic but makes **no DB writes**, even if `auto_create=true` |
| `update_existing` | boolean \| null | `null` | `null` = use plugin's **Duplicate Part Action** setting; `true` / `false` = explicit override |
| `full_response` | boolean | `false` | Include the full merged `PartData`, per-source dictionaries, parameters, and supplier data |

#### Concise Response (Default, `auto_create=false` or `dry_run=true`)

```json
{
  "mpn": "STM32F103C8T6",
  "found": true,
  "manufacturer": "STMicroelectronics",
  "description": "IC MCU 32BIT 64KB FLASH 48LQFP",
  "category_suggestion": {
    "id": 12,
    "path": "ICs > Microcontrollers",
    "score": 91,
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
  "message": "",
  "errors": []
}
```

#### Response when Part is Created (`auto_create=true`, `dry_run=false`)

```json
{
  "mpn": "STM32F103C8T6",
  "found": true,
  "manufacturer": "STMicroelectronics",
  "description": "IC MCU 32BIT 64KB FLASH 48LQFP",
  "category_suggestion": {
    "id": 12,
    "path": "ICs > Microcontrollers",
    "score": 91,
    "distributor_category": "Microcontrollers - MCU"
  },
  "duplicate": {
    "is_duplicate": false
  },
  "sources_queried": ["mouser", "digikey", "lcsc"],
  "sources_found": ["mouser", "lcsc"],
  "dry_run": false,
  "auto_create": true,
  "created": true,
  "action": "created",
  "part_id": 142,
  "part_name": "STM32F103C8T6",
  "message": "Part created successfully",
  "errors": []
}
```

`action` is one of: `"created"`, `"updated"`, or `"skipped"`.

#### Full Response Additions (`full_response=true`)

When `full_response=true`, the response additionally includes:

| Key | Type | Description |
|---|---|---|
| `merged` | object | Full merged `PartData` dictionary (all fields, normalized parameters) |
| `sources` | object | Per-source dictionaries: `{"mouser": {...}, "lcsc": {...}, ...}` |
| `parameters` | array | Normalized parameter list from the merged result |
| `supplier_data` | array | Aggregated supplier cards (used to create `SupplierPart` records) |

#### Required Permissions

| Scenario | Required Permission |
|---|---|
| `auto_create=false` or `dry_run=true` | None beyond valid authentication |
| `auto_create=true` and `dry_run=false` | `part.add_part` |

#### Examples

**cURL — Dry Run Preview:**
```bash
curl -X POST https://inventree.example.com/plugin/smartparts/api/v1/import/ \
  -H "Authorization: Token abc123yourtokenhere" \
  -H "Content-Type: application/json" \
  -d '{"mpn": "STM32F103C8T6", "dry_run": true, "full_response": true}'
```

**cURL — Ingest Part:**
```bash
curl -X POST https://inventree.example.com/plugin/smartparts/api/v1/import/ \
  -H "Authorization: Token abc123yourtokenhere" \
  -H "Content-Type: application/json" \
  -d '{"mpn": "STM32F103C8T6", "auto_create": true}'
```

**Python Script:**
```python
import requests

BASE_URL = "https://inventree.example.com"
TOKEN = "abc123yourtokenhere"
HEADERS = {
    "Authorization": f"Token {TOKEN}",
    "Content-Type": "application/json"
}

# 1. Preview lookup (dry run)
resp = requests.post(
    f"{BASE_URL}/plugin/smartparts/api/v1/import/",
    headers=HEADERS,
    json={"mpn": "STM32F103C8T6", "dry_run": True, "full_response": True}
)
resp.raise_for_status()
data = resp.json()
if data["found"]:
    print(f"Found: {data['manufacturer']} - {data['description']}")
    if data["category_suggestion"]:
        print(f"Category: {data['category_suggestion']['path']}")

# 2. Ingest part
create_resp = requests.post(
    f"{BASE_URL}/plugin/smartparts/api/v1/import/",
    headers=HEADERS,
    json={"mpn": "STM32F103C8T6", "auto_create": True}
)
result = create_resp.json()
if result.get("created"):
    print(f"Created part ID: {result['part_id']} ({result['part_name']})")
```

---

### POST api/v1/raw-lookup/

**Full path:** `POST /plugin/smartparts/api/v1/raw-lookup/`

Developer and diagnostics endpoint. Queries all enabled distributor APIs and returns the raw dictionary response per distributor. No merging, category mapping, or duplicate detection is applied.

#### Request Headers

```http
Content-Type: application/json
Authorization: Token <your-token>
```

#### Request Body Parameters

| Field | Type | Default | Description |
|---|---|---|---|
| `mpn` | string | **required** | Manufacturer Part Number to look up |

#### Response

```json
{
  "mpn": "STM32F103C8T6",
  "sources": {
    "mouser": {
      "mpn": "STM32F103C8T6",
      "manufacturer": "STMicroelectronics",
      "description": "ARM Microcontrollers - MCU ...",
      "stock_available": 4320
    },
    "digikey": { "error": "disabled" },
    "lcsc": {
      "mpn": "STM32F103C8T6",
      "supplier_sku": "C8734"
    },
    "element14": { "error": "disabled" },
    "tme": null
  },
  "queried_at": "2026-09-08T11:00:00Z"
}
```

**Distributor Result Values:**

| Value | Meaning |
|---|---|
| `{ ... }` | Successfully queried and returned a part data dictionary |
| `null` | Enabled distributor queried, but no matching part found |
| `{"error": "disabled"}` | Distributor disabled in plugin settings (not queried) |
| `{"error": "<msg>"}` | Distributor enabled but encountered an API or network exception |

All 5 distributor keys (`mouser`, `digikey`, `lcsc`, `element14`, `tme`) are always present in `sources`.

#### Required Permission

`part.view_part`

#### cURL Example

```bash
curl -X POST https://inventree.example.com/plugin/smartparts/api/v1/raw-lookup/ \
  -H "Authorization: Token abc123yourtokenhere" \
  -H "Content-Type: application/json" \
  -d '{"mpn": "STM32F103C8T6"}'
```

---

## Error Reference

All error responses return a standardized JSON structure:

```json
{
  "error": "Human-readable error explanation"
}
```

| HTTP Status | Meaning | Common Causes |
|---|---|---|
| `400 Bad Request` | Invalid payload | Missing or malformed JSON body, missing required `mpn` field |
| `401 Unauthorized` | Authentication failed | Missing `Authorization` header, invalid or expired InvenTree token |
| `403 Forbidden` | Permission denied | User lacks required InvenTree permission (`part.view_part` or `part.add_part`) |
| `405 Method Not Allowed` | Invalid HTTP method | Calling with GET, PUT, etc. (endpoints require POST) |
| `500 Internal Server Error` | Server error | Plugin failed to load or unexpected internal exception |

---

## Operational Notes

- **CSRF Exemption:** API v1 endpoints are `@csrf_exempt` to facilitate machine-to-machine integration.
- **Distributor Rate Limiting:** Rate limiting is handled internally per distributor client.
- **Workflow Recommendation:** Use `dry_run=true` to validate search and category mapping before executing with `auto_create=true`.
- **Duplicate Handling:** When `update_existing` is omitted or `null`, SmartParts respects the plugin's **Duplicate Part Action** configuration (`skip` vs `update`). Pass `update_existing: true` or `update_existing: false` to override this per call.
