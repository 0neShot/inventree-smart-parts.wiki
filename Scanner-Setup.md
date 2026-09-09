# Hardware Barcode Scanner Setup

This guide explains how to properly configure physical 2D barcode scanners to transmit ANSI MH10.8.2 / ISO/IEC 15434 DataMatrix barcodes into InvenTree without data corruption.

---

## ⚠️ The Keyboard Wedge Challenge

When scanning component packaging from distributors like **Mouser**, **DigiKey**, or manufacturers like **Texas Instruments** and **Würth Elektronik**, data fields (MPN, Quantity, Batch, Supplier SKU) are delimited by an invisible ASCII control character: the **Group Separator (GS)**, technically `\x1D` (ASCII 29).

### The Problem with Default Scanner Modes
By default, most handheld scanners (including the **Netum L8BL Pro**) operate in standard USB Keyboard Emulation (HID Wedge) mode. Because `\x1D` is an invisible non-printable control character, **standard operating systems (Windows, macOS, Linux) swallow it entirely**.

Without delimiters, a barcode containing:
```
[)>06 1PSTM32F103C8T6 Q10 1T2134 30PMSR123
```
Arrives at InvenTree as an unbroken string:
```
[)>061PSTM32F103C8T6Q101T213430PMSR123
```
This forces SmartParts to fall back to heuristic parsing, which is slower and risks ambiguity in complex part numbers.

---

## 🔧 The Solution: Character Replacement

To resolve this, configure your physical scanner firmware to intercept the invisible `\x1D` character internally and convert it into a printable character before sending keystrokes to the PC.

SmartParts natively supports the **Tilde (`~`)** as the standard replacement for the Group Separator.

---

## 📋 Step-by-Step Configuration (Netum Scanners)

If using a **Netum L8BL Pro** or any compatible Netum barcode scanner:

1. Open the official Netum character replacement guide: [Netum Edit - Replace Plugin Documentation](https://doc3.netum.net/plugins/edit-replace.html).
2. Scan the setup barcode to enter **Program Mode**.
3. Scan the barcode to enable the **Character Replace** feature.
4. Set the replacement rule:
   * **Target Character (HEX):** `1D` (Invisible ASCII Group Separator)
   * **Replacement Character (HEX):** `7E` (Printable ASCII Tilde `~`)
5. Scan the **Save & Exit** barcode on your scanner manual.

> 📸 **TODO (Screenshot):** [Netum scanner programming sheet with Character Replace setup barcodes highlighted.]

---

## 🔍 Configuring Other Scanner Brands (Zebra, Honeywell, Datalogic)

Most industrial 2D imagers support character replacement (also known as Data Formatting or ADF):

* **Zebra (Symbol):** In Zebra 123Scan, create an Advanced Data Formatting (ADF) rule: *Replace String `\x1D` with `~`*.
* **Honeywell:** In EZConfig for Scanning, configure *Data Formatting > Replace Character: `\x1D` with `~`*.
* **Datalogic:** In Aladdin, set *Data Editing > Character Replacement*.

> ✍️ **TODO (User Input):** [Document specific scanner model numbers and custom firmware profiles deployed in your warehouse.]

---

## 🧪 Verifying Scanner Configuration

SmartParts includes a built-in testing utility so you can verify your hardware without external terminal tools:

1. Open **The SmartParts Dashboard** in InvenTree (`/plugin/smartparts/`).
2. Open **API Settings > Scanner Diagnostics**.
3. Scan a distributor component label.
4. Verify that you clearly see `~` characters separating vendor fields:
   ```text
   [)>06~1PSTM32F103C8T6~Q10~1T2134~30PMSR123
   ```
5. When verified, SmartParts' high-speed stage-1 parser will automatically extract the MPN, quantity, batch, and SKU instantly.

> 📸 **TODO (Screenshot):** [SmartParts Scanner Diagnostic Tool showing clean tilde-delimited barcode output.]

---

## 🌐 Global UI Scanning & Native Barcode Discrimination

SmartParts injects its hardware scanner listener globally into the InvenTree web frontend (`/web/...`). Scanning works from any screen (Part details, Stock views, Dashboard, Settings) without manual focus or opening specific dialogs:

### 1. Native InvenTree Barcodes
When scanning internal InvenTree barcodes or QR codes, SmartParts discriminates internal objects from supplier MPNs and routes immediately to the native React UI without false part-import prompts:
* **Purchase Orders (`{"purchaseorder": <id>}` or `{"purchase_order": <id>}`):** Navigates directly to `/web/purchasing/purchase-order/<id>/`.
* **Build / Manufacturing Orders (`{"build": <id>}` or `{"build_order": <id>}`):** Navigates directly to `/web/manufacturing/build-order/<id>/`.
* **Sales Orders (`{"salesorder": <id>}` or `{"sales_order": <id>}`):** Navigates directly to `/web/sales/sales-order/<id>/`.
* **Return Orders (`{"returnorder": <id>}` or `{"return_order": <id>}`):** Navigates directly to `/web/sales/return-order/<id>/`.
* **Supplier Parts (`{"supplierpart": <id>}` or `{"supplier_part": <id>}`):** Navigates directly to `/web/purchasing/supplier-part/<id>/`.
* **Manufacturer Parts (`{"manufacturerpart": <id>}` or `{"manufacturer_part": <id>}`):** Navigates directly to `/web/part/manufacturer-part/<id>/`.
* **Stock Locations (`{"stocklocation": <id>}` or `INV-SL<id>`):** Navigates directly to `/web/stock/location/<id>/`.
* **Stock Items (`{"stockitem": <id>}` or `INV-SI<id>`):** Navigates directly to `/web/stock/item/<id>/`.
* **Internal Parts (`{"part": <id>}` or `INV-PA<id>`):** Navigates directly to `/web/part/<id>/`.
* **Unrecognized / Deleted internal objects:** Display an informational warning toast; under no circumstances will internal payloads prompt the user to import a new part.

### 2. Distributor Barcodes (Mouser, DigiKey, etc.)
When scanning 2D DataMatrix packaging:
* **Existing Part:** Directly navigates to the part's detail page (`/web/part/<id>/`).
* **Unknown Part (General Pages):** Prompts a confirmation modal with the sanitized MPN string offering to open the SmartParts import wizard.
* **On SmartParts Dashboard & Panels (Context-Aware Suppression):** When scanning while already viewing the SmartParts dashboard (`/plugin/smartparts/`) or the embedded SmartParts panel (`smartparts-panel`), the global redirect modal is completely suppressed. The scan is passed directly to the active page/panel search in the background without UI collision or obstruction.

---

## Next Steps

* Discover how the zero-click warehouse kiosk operates in [The PureScan Terminal](PureScan-Terminal).
* Review overall system architecture in [Architecture Overview](Architecture).