# LayerMix SL — IPO Chart & Stage Constants

## 1. Input-Process-Output (IPO) Chart

| Input | Process | Output |
| :--- | :--- | :--- |
| **Bird Count** (number of layer birds)<br>**Bird Age** (in weeks)<br>**Mixing Duration** (in days) | 1. **Validate inputs:** Reject zero, negative, or unrealistic values (e.g., age > 100 weeks, duration > 60 days).<br>2. **Determine stage:** Match bird age to Starter, Grower, Pre-Lay, or Layer.<br>3. **Loop over mixing days:** Accumulate daily feed needed (`bird_count × daily_intake_kg`) across the duration.<br>4. **Calculate nutrient weights (kg):** Multiply `total_feed_kg` by each stage's target nutrient percentage.<br>5. **Run warning checks:** Check for humid-climate spoilage risk (`duration > 14 days`) and upcoming stage transition during the batch. | **Feed Stage Name**<br>**Daily Feed Required (kg)**<br>**Total Batch Feed Required (kg)**<br>**Nutrient Breakdown (kg):**<br>• Crude Protein (kg)<br>• Calcium (kg)<br>• Energy / Carbs (kg)<br>• Crude Fiber (kg)<br>**Warnings / Reminders:**<br>• Spoilage alert (if applicable)<br>• Stage-transition notice (if applicable) |

---

## 2. Stage & Nutrient Constants Table

These predefined constants drive the logical design and nutrient-weight calculations:

| Feeding Stage | Age Range (Weeks) | Daily Feed per Bird (g) | Crude Protein (%) | Calcium (%) | Energy / Carbs (%) | Crude Fiber (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Starter** | 0 – 6 | 35 g (`0.035 kg`) | 20% (`0.20`) | 1.0% (`0.010`) | 60% (`0.60`) | 4.0% (`0.040`) |
| **Grower** | 7 – 15 | 65 g (`0.065 kg`) | 16% (`0.16`) | 1.2% (`0.012`) | 62% (`0.62`) | 5.0% (`0.050`) |
| **Pre-Lay** | 16 – 18 | 85 g (`0.085 kg`) | 17% (`0.17`) | 2.5% (`0.025`) | 60% (`0.60`) | 4.5% (`0.045`) |
| **Layer** | 19+ | 115 g (`0.115 kg`) | 16% (`0.16`) | 3.8% (`0.038`) | 58% (`0.58`) | 4.5% (`0.045`) |

---

## 3. Core Calculation Formulas

- `daily_feed_kg = bird_count × daily_intake_kg`
- `total_feed_kg = daily_feed_kg × mixing_days` *(calculated via loop across each day)*
- `protein_kg = total_feed_kg × protein_rate`
- `calcium_kg = total_feed_kg × calcium_rate`
- `energy_kg = total_feed_kg × energy_rate`
- `fiber_kg = total_feed_kg × fiber_rate`

---

## 4. Warning Threshold Constants

- **Spoilage Alert:** Triggered when `mixing_days > 14` (high risk of moisture, clumping, and mold in Sierra Leone's humid climate).
- **Stage-Transition Alert:** Triggered if the birds' ending age (`start_age_weeks + (mixing_days / 7)`) crosses into the next feeding stage during the batch.

---
*Note: Nutrient percentages are simplified logical constants for PROG101 systems analysis. Actual farm rations may be adjusted by local extension officers or veterinarians.*
