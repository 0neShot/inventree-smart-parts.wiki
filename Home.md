# Welcome to the SmartParts Wiki

Welcome to the official documentation for **SmartParts** – the advanced automated part creation and API integration plugin for [InvenTree](https://inventree.org/).

SmartParts bridges the gap between your physical inventory and major electronic component distributors. It allows you to scan barcodes or search for MPNs and automatically imports comprehensive part data, parameters, multiple supplier links, and pricing tiers directly into your database.

---

## 📖 Table of Contents

### 🚀 Getting Started
* **[Installation Guide](Installation)**: How to install and enable the plugin via the InvenTree UI.
* **[Configuration & API Keys](Configuration)**: Setting up your credentials for Mouser, DigiKey, and other suppliers.

### 💻 User Guide
* **[The SmartParts Dashboard](Dashboard)**: Searching, editing, and importing new parts.
* **[The PureScan Terminal](PureScan-Terminal)**: Using the distraction-free kiosk mode for warehouse environments.
* **[Understanding the Edit-Tracker](Edit-Tracking)**: How the UI prevents accidental data overrides.

### 🔧 Hardware & Admin Guide
* **[Hardware Scanner Setup (Important!)](Scanner-Setup)**: How to configure your physical barcode scanner to properly transmit DataMatrix GS characters (Keyboard Wedge fixes).
* **[Multi-Supplier Aggregation](Multi-Supplier)**: How SmartParts handles parts available at multiple distributors simultaneously.
* **[Troubleshooting & Diagnostic Tools](Troubleshooting)**: Using the built-in scanner diagnostics and reading server logs.

### 🛠️ Developer Documentation
* **[Architecture Overview](Architecture)**: Understanding the data pipeline (Fetch -> Merge -> Sanitize -> Create).
* **[Adding a New Supplier API](Adding-Suppliers)**: Guidelines for writing new API wrappers.
* **[REST API Reference](API-Reference)**: Token-authenticated external API for programmatic MPN lookup and part ingestion (`/api/v1/`).

---

## 💡 Key Features at a Glance

* **Multi-Supplier Support:** Scan once, get supplier links and pricing from Mouser, DigiKey, and more simultaneously.
* **Robust Barcode Parsing:** Industrial-grade DataMatrix parsing capable of handling stripped Keyboard Wedge inputs.
* **Smart Parameter Sanitization:** Automatically cleans up useless API data (like `-` or `N/A`) before it hits your database.
* **Intelligent Category Matching:** Multi-stage heuristics to map distributor categories to your internal InvenTree categories.
* **Kiosk-Ready:** Includes a dedicated, touch-friendly UI for warehouse terminals.

---

*Found a bug or have a feature request? Please open an issue on our [main GitHub repository](https://github.com/0neShot/SmartParts/issues).*