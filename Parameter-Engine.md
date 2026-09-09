# Parameter Engine & Normalization

Distributor APIs return vast quantities of noisy, non-standardized technical parameters. For example, a single resistor might arrive with *"Resistance"*, *"Resistance (Ohms)"*, *"Ohms"*, or *"Value"*, formatted as `"10k"`, `"10000"`, `"10 kOhms"`, or `"0.01M"`.

SmartParts features a dedicated **Parameter Engine & Normalizer** (`services/parameter_normalizer.py`) that standardizes engineering values into canonical SI formats and restricts imported parameters to relevant category templates.

---

## ⚡ SI Unit Normalization System

The normalizer automatically converts raw vendor strings into standard SI units:

### 1. Supported Base Units (`UnitDef`)
SmartParts maintains canonical representations and alias tables for all common electronics units:
* **Capacitance:** `F` (aliases: `farad`, `fd`, preferred display: `pF`, `nF`, `µF`)
* **Resistance:** `Ω` (aliases: `ohm`, `ohms`, `r`, preferred display: `Ω`, `kΩ`, `MΩ`)
* **Inductance:** `H` (aliases: `henry`, `henrys`, preferred display: `nH`, `µH`, `mH`)
* **Voltage & Current:** `V` (`mV`, `V`, `kV`), `A` (`nA`, `µA`, `mA`, `A`)
* **Power & Frequency:** `W` (`mW`, `W`), `Hz` (`Hz`, `kHz`, `MHz`, `GHz`)
* **Temperature:** `°C` (`deg c`, `celsius`)

### 2. Engineering Shorthand Parser
Component packages and distributor labels frequently use shorthand where the multiplier letter replaces the decimal point:
* `4k7` $\rightarrow$ **`4.7 kΩ`**
* `2R2` $\rightarrow$ **`2.2 Ω`**
* `1M0` $\rightarrow$ **`1.0 MΩ`**
* `0.00001F` $\rightarrow$ **`10 µF`** (scientific notation converted to ideal $[1, 1000)$ range)

### 3. Useless Value Sanitization
Placeholder and sentinel values are discarded before hitting your database:
```python
EMPTY_SENTINELS = {"", "-", "--", "---", "n/a", "na", "null", "none", "unknown", "not specified", "tbd"}
```

---

## 🛡️ Category-Scoped Filtering (`LIMIT_PARAMETERS_TO_CATEGORY`)

By default, SmartParts enables `LIMIT_PARAMETERS_TO_CATEGORY=True`.

When enabled, the plugin cross-references all incoming distributor parameters against the **Parameter Templates** defined in InvenTree for the part's category. Any parameter not explicitly permitted by your category templates is excluded from import.

### Ancestor Category Inheritance
Components in sub-categories automatically inherit parameter templates defined on all parent and ancestor categories.

For example:
```
Electronic Components (Parent)
   └── Parameters: [RoHS Compliant, Package / Case]
   └── Passive Components
          └── Parameters: [Operating Temperature]
          └── Capacitors > Ceramic
                 └── Parameters: [Capacitance, Voltage Rating, Dielectric]
```
A part assigned to `Capacitors > Ceramic` inherits all 6 parameter templates across the entire branch.

### Child-Over-Parent Precedence
If both a parent category and a leaf category define a template with the same name, **the deepest (child) category's definition takes precedence**:
```python
ancestors = list(category.get_ancestors(include_self=True))
ancestors.reverse()  # Leaf category evaluated first; never overwritten by parent
```

---

## 🎯 Parameter Matching Priorities

When matching distributor parameters against category templates, SmartParts applies a three-tiered match hierarchy:

1. **Priority 1 (Exact Case-Insensitive Match):**
   * Raw vendor parameter name matches template name directly (e.g. `"tolerance"` $\rightarrow$ `"Tolerance"`).
2. **Priority 2 (Sanitized Punctuation Match):**
   * Matches after removing dashes, slashes, and whitespace (e.g. `"package-case"` $\rightarrow$ `"Package / Case"`).
3. **Priority 3 (Canonical Alias & Learned Mapping):**
   * Resolves common distributor synonyms via `PARAMETER_MAP` and `LEARNED_PARAMETER_MAPPINGS` (e.g. `"capacitance - value"` $\rightarrow$ `"Capacitance"`, `"rated power"` $\rightarrow$ `"Power"`).

If multiple distributor parameters resolve to the same template, the higher priority match wins, and the conflicting parameter is moved to `dropped_parameters`.

---

## 🔍 Unmapped Key Fallback & Unknown Parameter Tracking

SmartParts actively tracks parameter names it has never encountered:

* **`TRACKED_UNKNOWN_PARAMETERS`:** Whenever an incoming distributor parameter cannot be mapped to a known canonical template, SmartParts records the raw name and increments an occurrence counter.
* **Reviewing Unknown Parameters:** Navigate to **Plugin Settings > Smart Parts** to review frequent unmapped parameters.
* **Creating Learned Mappings:** Add mappings to `LEARNED_PARAMETER_MAPPINGS` (e.g. `{"vds breakdown": "Drain-Source Breakdown Voltage"}`). Future imports will automatically resolve this key.

> 📸 **TODO (Screenshot):** [Parameter Settings panel showing Tracked Unknown Parameters JSON editor.]

> ✍️ **TODO (User Input):** [Document internal naming conventions for custom electrical parameters.]

---

## Next Steps

* See how the category whitelist updates live in [The SmartParts Dashboard](Dashboard).
* Review programmatic parameter inspection in [REST API Reference](API-Reference).
