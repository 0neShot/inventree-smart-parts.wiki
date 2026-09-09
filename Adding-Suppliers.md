# Adding a New Supplier API

SmartParts features an extensible architecture that makes adding a new component distributor straightforward. All distributor clients inherit from a common base class and map vendor-specific JSON responses to a normalized internal data structure.

---

## 🛠️ Step 1: Subclass `BaseApiClient`

Create a new file in `data/plugins/inventree_smart_parts/api_clients/` (e.g. `arrow.py`):

```python
import logging
from typing import Optional, Dict, Any, List

from .base import (
    BaseApiClient,
    PartData,
    PriceBreak,
    PartParameter,
    ApiError,
    ApiAuthError,
)

logger = logging.getLogger("inventree_smart_parts.api.arrow")

class ArrowClient(BaseApiClient):
    """Client for the Arrow Electronics REST API."""

    SOURCE_NAME = "arrow"
    BASE_URL = "https://api.arrow.com/itemservice/v4/en/usd"

    def __init__(self, api_key: str, **kwargs):
        super().__init__(**kwargs)
        self.api_key = api_key
        # Enforce rate limiting: 0.5s between requests
        self._min_request_interval = 0.5

    def search_by_mpn(self, mpn: str) -> Optional[PartData]:
        """Search for a part by MPN and return normalized PartData."""
        if not self.api_key:
            raise ApiAuthError("Arrow API key not configured")

        url = f"{self.BASE_URL}/search"
        headers = {"Authorization": f"Bearer {self.api_key}"}
        payload = {"mpn": mpn}

        logger.info(f"[Arrow] Searching for MPN: {mpn}")
        data = self._request("POST", url, headers=headers, json_data=payload)

        # Parse vendor JSON and return PartData
        return self._normalize_response(data, mpn)

    def test_connection(self) -> Dict[str, Any]:
        """Verify API key validity against a lightweight test query."""
        try:
            self.search_by_mpn("STM32F103C8T6")
            return {"success": True, "message": "Arrow connection successful"}
        except Exception as e:
            return {"success": False, "message": str(e)}

    def _normalize_response(self, data: Dict, mpn: str) -> Optional[PartData]:
        # Extract vendor fields and populate PartData
        part = PartData(
            mpn=mpn,
            manufacturer=data.get("manufacturer", ""),
            description=data.get("description", ""),
            source=self.SOURCE_NAME,
            supplier_name="Arrow Electronics",
            supplier_sku=data.get("partNumber", mpn),
            supplier_url=data.get("url", ""),
            datasheet_url=data.get("datasheetUrl", ""),
            image_url=data.get("imageUrl", ""),
            stock_available=data.get("invQuantity", 0),
        )
        return part
```

---

## 🔒 Step 2: Rate Limiting & Error Sanitization

`BaseApiClient` provides built-in protections that you must respect:

1. **Rate Limiting:** Always call `self._rate_limit()` before making HTTP calls (handled automatically if you use `self._request()`).
2. **Error Sanitization:** When catching exceptions that might contain URLs with sensitive query tokens, wrap the error message with `sanitize_error_message(str(e))` to prevent leaking credentials into logs:
   ```python
   from .base import sanitize_error_message
   cleaned_error = sanitize_error_message(str(e))
   ```

---

## ⚙️ Step 3: Register Settings in `core.py`

Expose the new distributor's credentials in `SmartPartsPlugin.SETTINGS`:

```python
# ── Arrow ──
"ARROW_API_KEY": {
    "name": "Arrow API Key",
    "description": "API key for Arrow Electronics REST API",
    "default": "",
},
"ARROW_ENABLED": {
    "name": "Enable Arrow",
    "description": "Enable or disable Arrow as a data source",
    "default": False,
    "validator": bool,
},
```

Also update the default `API_PRIORITY` description to include the new token: `arrow`.

---

## 🔌 Step 4: Register in `views.py`

1. Update `_run_all_api_searches()` to instantiate and execute the new client when enabled.
2. Add the provider token to the connection test dispatcher in `test_connection()`.
3. Add the provider key to `all_known_sources` in `api_v1_raw_lookup()`.

---

## 🧪 Step 5: Unit Testing

Add a unit test in `tests/test_api_clients.py` mocking vendor responses:

```python
from unittest.mock import patch, MagicMock
from inventree_smart_parts.api_clients.arrow import ArrowClient

@patch("requests.Session.request")
def test_arrow_lookup_success(mock_request):
    mock_resp = MagicMock()
    mock_resp.status_code = 200
    mock_resp.json.return_value = {
        "manufacturer": "STMicroelectronics",
        "description": "MCU 32-bit",
        "partNumber": "STM32F103C8T6-ND",
    }
    mock_request.return_value = mock_resp

    client = ArrowClient(api_key="test_key")
    part = client.search_by_mpn("STM32F103C8T6")
    assert part is not None
    assert part.manufacturer == "STMicroelectronics"
```

> ✍️ **TODO (User Input):** [List prospective regional distributors and API endpoints your organization intends to integrate.]

---

## Next Steps

* Review external REST endpoints in [REST API Reference](API-Reference).
* Review full system architecture in [Architecture Overview](Architecture).
