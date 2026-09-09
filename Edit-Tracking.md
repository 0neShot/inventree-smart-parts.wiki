# Understanding the Edit-Tracker

When managing component libraries, accidental data overwrites can corrupt validated CAD attributes, custom manufacturing notes, or verified internal footprints.

SmartParts includes an integrated **Edit-Tracking & Diffing System** that provides clear visual feedback and prevents unintended data destruction.

---

## 🔍 Database Diffing on Existing Parts

When you search for an MPN that already exists in InvenTree, SmartParts automatically queries the existing database record (`/plugin/smartparts/api/part/<id>/`) and performs a field-by-field diff against the incoming distributor data.

### Field-Level Change Indicators
* **Modified Values:** Fields where the distributor value differs from your current database entry are highlighted with a distinct border (`.sp-input-changed`).
* **Original Value Reference:** The existing InvenTree value is displayed directly below the input field in an audit reference note:
  ```html
  <span class="sp-ref-note">Current: "STM32F103C8T6 - ARM Cortex-M3 MCU"</span>
  ```
* **Local Media Protection:** If InvenTree already hosts a local component image (`/media/part_images/...`), SmartParts preserves your local file and does not flag the distributor's remote image URL as a change.

> 📸 **TODO (Screenshot):** [Live Editor showing field comparison with `.sp-input-changed` highlighting and reference notes.]

---

## ✍️ Manual Input Tracking (Dirty Checking)

As operators type or modify values in the editor, SmartParts actively tracks dirty fields:

1. Every editable control receives a `data-original` attribute storing its initial state upon load.
2. The `trackEdit(el)` listener compares the live text value against `data-original`.
3. If changed, the element receives an orange focus style (`.sp-input-edited`), clearly indicating fields that will overwrite defaults.
4. Reverting the text back to the original value immediately clears the highlight.

---

## 🏷️ Parameter Comparison Badges

The technical parameter table classifies every attribute with color-coded status badges:

| Badge | Status Code | Meaning | Operator Action |
|---|---|---|---|
| `<span class="sp-badge sp-badge-new">⚡ NEW</span>` | `new` | Discovered by the distributor API; does not exist in the InvenTree database. | Safe to import; expands component attributes. |
| `<span class="sp-badge sp-badge-warn">⚠ changed</span>` | `changed` | Exists in InvenTree, but the supplier returned a different value or unit. | Review the displayed previous value note before saving. |
| `<span class="sp-badge sp-badge-db">DB</span>` | `db_only` | Exists in your InvenTree database, but the distributor API did not return it. | Retained automatically so existing library data is never lost. |
| `<span class="sp-badge sp-badge-new">MANUAL</span>` | `manual` | Added directly by the operator via the **Add Parameter** button. | Editable name, value, and unit; immune to automated category filtering. |

> 📸 **TODO (Screenshot):** [Parameter diff table showing `⚡ NEW`, `⚠ changed`, `DB`, and `MANUAL` badges in a single view.]

---

## 🛡️ Category Switching Preservation

A common workflow friction occurs when an operator selects a category, types custom notes or parameters, and then switches to a more specific sub-category.

SmartParts guarantees:
* **Manual Rows Protected:** Rows flagged with `data-manual="true"` are never deleted when category filters update.
* **Pre-Existing DB Rows Protected:** Rows flagged with `status="db_only"` or `status="changed"` persist through category changes.
* **Distributor Whitelist Dynamic:** Only incoming distributor parameters are filtered against the newly selected category's template whitelist.

---

## ⚙️ Duplicate Part Policies

The global behavior for existing parts is configured under **Plugin Settings > Duplicate Part Action** (`DUPLICATE_ACTION`):

* **`ask` (Default):** Prompts the operator with the existing part details and allows them to decide between updating the record or skipping.
* **`update`:** Automatically merges new supplier links, price breaks, and missing parameters into the existing part without creating a duplicate.
* **`skip`:** Refuses creation if a duplicate MPN/Manufacturer combination is found.

> ✍️ **TODO (User Input):** [Document your engineering team's policy for overwriting existing component parameters vs retaining internal engineering values.]

---

## Next Steps

* Learn how multiple distributor feeds are merged in [Multi-Supplier Aggregation](Multi-Supplier).
* Explore the parameter whitelist engine in [Parameter Engine & Normalization](Parameter-Engine).
