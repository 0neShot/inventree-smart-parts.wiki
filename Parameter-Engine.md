# Parameter Engine & Normalization

Distributor APIs return vast quantities of noisy, non-standardized technical parameters. For example, a single resistor might arrive with *"Resistance"*, *"Resistance (Ohms)"*, *"Ohms"*, or *"Value"*, formatted as `"10k"`, `"10000"`, `"10 kOhms"`, or `"0.01M"`.

SmartParts features a dedicated **Parameter Engine & Normalizer** (`services/parameter_normalizer.py`) that standardizes engineering values into canonical SI formats, restricts imported parameters to relevant category templates, and maintains an audit trail of filtered parameters.

---

## ⚡ SI Unit Normalization System

The normalizer converts raw vendor strings into standard SI engineering units with appropriate prefixes:

### 1. Supported Base Units (`UnitDef`)
SmartParts maintains canonical representations and alias tables for electronic parameters:
* **Capacitance:** `F` (aliases: `farad`, `fd`; preferred display: `pF`, `nF`, `µF`)
* **Resistance:** `Ω` (aliases: `ohm`, `ohms`, `r`; preferred display: `Ω`, `kΩ`, `MΩ`)
* **Inductance:** `H` (aliases: `henry`, `henrys`; preferred display: `nH`, `µH`, `mH`)
* **Voltage:** `V` (`mV`, `V`, `kV`)
* **Current:** `A` (`pA`, `nA`, `µA`, `mA`, `A`)
* **Power:** `W` (`µW`, `mW`, `W`, `kW`)
* **Frequency:** `Hz` (`Hz`, `kHz`, `MHz`, `GHz`)
* **Temperature:** `°C` (`deg c`, `celsius`)

### 2. Engineering Shorthand Parser
Component packaging and distributor labels frequently use shorthand where multiplier letters replace decimal points:
* `4k7` $\rightarrow$ **`4.7 kΩ`**
* `2R2` $\rightarrow$ **`2.2 Ω`**
* `1M0` $\rightarrow$ **`1.0 MΩ`**
* `47n` $\rightarrow$ **`47 nF`**
* `0.00001F` $\rightarrow$ **`10 µF`** (scientific decimal notation scaled to preferred $[1, 1000)$ range)

### 3. Useless Value Filtering
Placeholder and sentinel values commonly returned by distributors are stripped before reaching the database:
```python
EMPTY_SENTINELS = {
    "", "-", "--", "---", "n/a", "na", "null", "none",
    "unknown", "not specified", "tbd", "see datasheet"
}
```

---

## 🛡️ Category-Scoped Filtering (`LIMIT_PARAMETERS_TO_CATEGORY`)

When `LIMIT_PARAMETERS_TO_CATEGORY=True` (enabled by default), SmartParts prevents parameter bloat by cross-referencing incoming distributor parameters against the **Parameter Templates** defined in InvenTree for the part's category. Any parameter not explicitly permitted by your category templates is excluded from import.

### 1. Ancestor Category Inheritance
Components in child categories automatically inherit parameter templates defined on all parent and ancestor categories up to the root:

```text
Electronic Components (Root)
   └── Templates: [RoHS Status, Package / Case, Mounting Type]
   └── Passive Components
          └── Templates: [Operating Temperature]
          └── Capacitors > Ceramic (Leaf)
                 └── Templates: [Capacitance, Voltage Rating, Dielectric]
```

A part assigned to `Capacitors > Ceramic` inherits all 7 parameter templates across the entire branch.

### 2. Child-Over-Parent Precedence
If both an ancestor category and a leaf category define a template with the same name, **the deepest (child) category's definition takes precedence**:

```python
ancestors = list(category.get_ancestors(include_self=True))
ancestors.reverse()  # Leaf category evaluated first; never overwritten by parent
```

This allows specialized sub-categories to override default units or formatting defined on broad parent categories.

### 3. Structural Category Rejection
InvenTree allows categories to be marked as `structural=True` (intended solely as folder organizers, not for containing parts). SmartParts rejects part assignment to structural categories and requires selection of a valid leaf category. If an API request targets a structural category, it returns an HTTP 400 error and executes an atomic rollback.

---

## 🎯 Parameter Matching Priorities

When matching incoming distributor parameters against category templates, SmartParts applies a three-tiered match hierarchy:

1. **Priority 1 (Exact Case-Insensitive Match):**
   * Raw vendor parameter name matches template name directly (e.g. `"tolerance"` $\rightarrow$ `"Tolerance"`).
2. **Priority 2 (Sanitized Punctuation Match):**
   * Matches after removing dashes, slashes, and whitespace (e.g. `"package-case"` $\rightarrow$ `"Package / Case"`).
3. **Priority 3 (Canonical Alias & Learned Mapping):**
   * Resolves common distributor synonyms via `PARAMETER_MAP` and `LEARNED_PARAMETER_MAPPINGS` (e.g. `"capacitance - value"` $\rightarrow$ `"Capacitance"`, `"rated power"` $\rightarrow$ `"Power"`).

If multiple distributor parameters resolve to the same template, the higher priority match wins, and the conflicting parameter is moved to `dropped_parameters`.

---

## 📊 Dropped Parameters Audit & Reporting

Parameters filtered out by `LIMIT_PARAMETERS_TO_CATEGORY` are never silently lost. They are returned in an audit list in dry-run previews, full API responses, and the Live Editor UI:

```json
"dropped_parameters": [
  {
    "supplier_key": "Factory Pack Quantity",
    "value": "4000",
    "reason": "not_in_category_templates"
  },
  {
    "supplier_key": "Moisture Sensitivity Level",
    "value": "MSL 1",
    "reason": "not_in_category_templates"
  }
]
```

---

## 🔍 Category Parameter Whitelist API

SmartParts provides a dedicated endpoint to inspect templates for any category hierarchy:

* **Endpoint:** `GET /plugin/smartparts/api/category/parameters/?category_id=<id>`
* **Validation (POST):** `POST /plugin/smartparts/api/category/parameters/` with a payload of candidate attributes tests which attributes will be accepted versus dropped.

---

## 🧠 Unknown Parameter Tracking & Learning

* **`TRACKED_UNKNOWN_PARAMETERS`:** Whenever an incoming distributor parameter cannot be mapped to a known canonical template, SmartParts records the raw name and increments an occurrence counter in plugin settings.
* **`LEARNED_PARAMETER_MAPPINGS`:** When operators map a previously unknown parameter in the UI, SmartParts remembers the mapping for future automated imports (e.g. `{"vds breakdown": "Drain-Source Breakdown Voltage"}`).

---

## Next Steps

* Review parameter diff badges in [Understanding the Edit-Tracker](Edit-Tracking).
* Review programmatic parameter inspection in [REST API Reference](API-Reference).
* Review overall system architecture in [Architecture Overview](Architecture).
