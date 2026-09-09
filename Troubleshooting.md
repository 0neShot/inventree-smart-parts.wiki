# Troubleshooting & Diagnostic Tools

This guide outlines diagnostic procedures, built-in testing tools, and log inspection techniques for resolving issues in SmartParts.

---

## 🧪 Built-In Diagnostic Tools

SmartParts provides dedicated utilities to test hardware and network connections without leaving the web browser.

### 1. Hardware Scanner Diagnostic Tool
Located within the SmartParts Dashboard under **API Settings > Scanner Diagnostics**:
* Displays raw character streams received from physical USB/Bluetooth barcode scanners.
* Verifies whether your scanner transmits the invisible ASCII 29 Group Separator (`\x1D`) or its configured substitute (`~` Tilde).
* If scans appear as one long un-delimited string, refer to the [Hardware Scanner Setup](Scanner-Setup) guide.

> 📸 **TODO (Screenshot):** [Scanner Diagnostic Tool modal displaying raw captured DataMatrix barcode strings.]

---

### 2. Distributor Connection Tester
Test external API credentials and network latency individually:
* Accessible via the UI or directly through the endpoint:
  ```
  POST /plugin/smartparts/api/test-connection/<provider>/
  ```
  Where `<provider>` is one of: `mouser`, `digikey`, `lcsc`, `element14`, or `tme`.
* **Expected Response:**
  ```json
  {
    "success": true,
    "message": "Connected to Mouser API successfully",
    "details": { "status_code": 200, "latency_ms": 245 }
  }
  ```

---

## 📋 Activity Log Viewer

SmartParts maintains a dedicated activity log for auditability:

* **Web UI:** Navigate to `https://<your-inventree-url>/plugin/smartparts/logs/`
* **JSON API:** `GET /plugin/smartparts/api/logs/?level=ERROR&limit=200`
* **Log Retention:** Automatically purged according to the `LOG_RETENTION_DAYS` setting (default: 30 days).

> 📸 **TODO (Screenshot):** [SmartParts Activity Log viewer showing info and warning log entries with timestamps.]

---

## ⚠️ Common Issues & Solutions

### 1. "Refused structural category: Category is structural and cannot hold parts"
* **Cause:** InvenTree forbids assigning components directly to **Structural** categories (which act purely as parent folder headers).
* **Fix:** Select a leaf (non-structural) category. If the auto-matcher landed on a structural category, ensure appropriate leaf sub-categories exist (e.g. `Capacitors > Ceramic` rather than just `Capacitors`).

---

### 2. "DigiKey authentication failed: 401 Unauthorized"
* **Cause:** Expired or incorrect `DIGIKEY_CLIENT_ID` or `DIGIKEY_CLIENT_SECRET`.
* **Fix:** Log into the [DigiKey Developer Portal](https://developer.digikey.com/), verify that your application is in **Production** mode (not Sandbox), and generate a new Client Secret if necessary.

---

### 3. "Mouser API returned HTTP 403: Forbidden"
* **Cause:** The Mouser Search API v2 key is invalid, inactive, or daily quota has been exceeded (standard limit is 1,000 queries/day).
* **Fix:** Verify key activation on [Mouser API Hub](https://www.mouser.com/api-search/).

---

### 4. Barcode Scans Fall Back to Heuristic Parser (Slow/Inaccurate)
* **Cause:** The barcode scanner is operating in standard USB Keyboard Wedge mode and stripping `\x1D` control characters.
* **Fix:** Configure your scanner firmware to replace ASCII `\x1D` with `~` as documented in [Hardware Scanner Setup](Scanner-Setup).

---

### 5. Part Images Show Broken Placeholders
* **Cause:** When running InvenTree in production (`DEBUG=False`) without a reverse proxy (Nginx/Caddy), media files served by Django can be blocked.
* **Fix:** SmartParts automatically mounts an auth-exempt route for `/media/` on startup. If broken images persist, verify that Docker volume permissions allow the InvenTree worker to write to `/home/inventree/data/media/`.

---

## 🛠️ Server & Container Debugging

For deep server-side diagnostics, inspect the InvenTree Docker containers:

```bash
# View live container logs
docker compose logs -f inventree-server

# If using the development Makefile
make logs

# Open an interactive Django shell inside InvenTree
make shell
```

> ✍️ **TODO (User Input):** [Document internal IT escalation contacts and API key renewal schedules.]

---

## Next Steps

* Review plugin internal structure in [Architecture Overview](Architecture).
* Learn how to write custom distributor integrations in [Adding a New Supplier API](Adding-Suppliers).
