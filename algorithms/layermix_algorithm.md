# LayerMix SL — Numbered Algorithm

**Purpose:** Step-by-step logical procedure to determine the correct layer feeding stage, calculate daily and total batch feed (kg), break total feed down into exact nutrient weights (kg), and flag spoilage or stage-transition warnings.

---

1. **START**
2. **Display** welcome banner for *LayerMix SL*.
3. **Prompt** the user to enter:
   - `bird_count` (number of layer birds)
   - `age_weeks` (current age of birds in weeks)
   - `mixing_days` (number of days the mixed batch should last)
4. **Validate inputs:**
   - If `bird_count <= 0`, display an error message and stop.
   - If `age_weeks < 0` or `age_weeks > 100`, display an error message and stop.
   - If `mixing_days <= 0` or `mixing_days > 60`, display an error message and stop.
5. **Determine feeding stage and constants** based on `age_weeks`:
   - If `age_weeks <= 6`: Set stage = `"Starter"`, `daily_intake_kg = 0.035`, `protein_rate = 0.20`, `calcium_rate = 0.010`, `energy_rate = 0.60`, `fiber_rate = 0.040`.
   - Else if `age_weeks <= 15`: Set stage = `"Grower"`, `daily_intake_kg = 0.065`, `protein_rate = 0.16`, `calcium_rate = 0.012`, `energy_rate = 0.62`, `fiber_rate = 0.050`.
   - Else if `age_weeks <= 18`: Set stage = `"Pre-Lay"`, `daily_intake_kg = 0.085`, `protein_rate = 0.17`, `calcium_rate = 0.025`, `energy_rate = 0.60`, `fiber_rate = 0.045`.
   - Else: Set stage = `"Layer"`, `daily_intake_kg = 0.115`, `protein_rate = 0.16`, `calcium_rate = 0.038`, `energy_rate = 0.58`, `fiber_rate = 0.045`.
6. **Calculate daily feed required:**
   - `daily_feed_kg = bird_count * daily_intake_kg`
7. **Initialize** `total_feed_kg = 0`.
8. **Repeat for each day** from `day = 1` to `mixing_days`:
   - `total_feed_kg = total_feed_kg + daily_feed_kg`
9. **Calculate nutrient weight breakdown (kg):**
   - `protein_kg = total_feed_kg * protein_rate`
   - `calcium_kg = total_feed_kg * calcium_rate`
   - `energy_kg = total_feed_kg * energy_rate`
   - `fiber_kg = total_feed_kg * fiber_rate`
10. **Check spoilage risk:**
    - If `mixing_days > 14`, set `spoilage_warning = "WARNING: Mixing more than 14 days of feed risks moisture and mold spoilage in Sierra Leone's humid climate."`
    - Else, set `spoilage_warning = "OK: Batch duration is within the safe storage window."`
11. **Check stage-transition alert:**
    - Calculate `end_age_weeks = age_weeks + (mixing_days / 7)`.
    - If `stage == "Starter"` and `end_age_weeks > 6`, OR `stage == "Grower"` and `end_age_weeks > 15`, OR `stage == "Pre-Lay"` and `end_age_weeks > 18`:
      - Set `transition_warning = "REMINDER: Birds will move to the next feeding stage during this batch."`
    - Else:
      - Set `transition_warning = "None."`
12. **Display output report:**
    - Feed Stage
    - Daily Feed Required (kg)
    - Total Batch Feed Required (kg)
    - Nutrient Breakdown: Protein (kg), Calcium (kg), Energy/Carbs (kg), Fiber (kg)
    - Spoilage Warning
    - Stage-Transition Reminder
13. **END**# LayerMix SL — Numbered Algorithm

**Purpose:** Step-by-step logical procedure to determine the correct layer feeding stage, calculate daily and total batch feed (kg), break total feed down into exact nutrient weights (kg), and flag spoilage or stage-transition warnings.

---

1. **START**
2. **Display** welcome banner for *LayerMix SL*.
3. **Prompt** the user to enter:
   - `bird_count` (number of layer birds)
   - `age_weeks` (current age of birds in weeks)
   - `mixing_days` (number of days the mixed batch should last)
4. **Validate inputs:**
   - If `bird_count <= 0`, display an error message and stop.
   - If `age_weeks < 0` or `age_weeks > 100`, display an error message and stop.
   - If `mixing_days <= 0` or `mixing_days > 60`, display an error message and stop.
5. **Determine feeding stage and constants** based on `age_weeks`:
   - If `age_weeks <= 6`: Set stage = `"Starter"`, `daily_intake_kg = 0.035`, `protein_rate = 0.20`, `calcium_rate = 0.010`, `energy_rate = 0.60`, `fiber_rate = 0.040`.
   - Else if `age_weeks <= 15`: Set stage = `"Grower"`, `daily_intake_kg = 0.065`, `protein_rate = 0.16`, `calcium_rate = 0.012`, `energy_rate = 0.62`, `fiber_rate = 0.050`.
   - Else if `age_weeks <= 18`: Set stage = `"Pre-Lay"`, `daily_intake_kg = 0.085`, `protein_rate = 0.17`, `calcium_rate = 0.025`, `energy_rate = 0.60`, `fiber_rate = 0.045`.
   - Else: Set stage = `"Layer"`, `daily_intake_kg = 0.115`, `protein_rate = 0.16`, `calcium_rate = 0.038`, `energy_rate = 0.58`, `fiber_rate = 0.045`.
6. **Calculate daily feed required:**
   - `daily_feed_kg = bird_count * daily_intake_kg`
7. **Initialize** `total_feed_kg = 0`.
8. **Repeat for each day** from `day = 1` to `mixing_days`:
   - `total_feed_kg = total_feed_kg + daily_feed_kg`
9. **Calculate nutrient weight breakdown (kg):**
   - `protein_kg = total_feed_kg * protein_rate`
   - `calcium_kg = total_feed_kg * calcium_rate`
   - `energy_kg = total_feed_kg * energy_rate`
   - `fiber_kg = total_feed_kg * fiber_rate`
10. **Check spoilage risk:**
    - If `mixing_days > 14`, set `spoilage_warning = "WARNING: Mixing more than 14 days of feed risks moisture and mold spoilage in Sierra Leone's humid climate."`
    - Else, set `spoilage_warning = "OK: Batch duration is within the safe storage window."`
11. **Check stage-transition alert:**
    - Calculate `end_age_weeks = age_weeks + (mixing_days / 7)`.
    - If `stage == "Starter"` and `end_age_weeks > 6`, OR `stage == "Grower"` and `end_age_weeks > 15`, OR `stage == "Pre-Lay"` and `end_age_weeks > 18`:
      - Set `transition_warning = "REMINDER: Birds will move to the next feeding stage during this batch."`
    - Else:
      - Set `transition_warning = "None."`
12. **Display output report:**
    - Feed Stage
    - Daily Feed Required (kg)
    - Total Batch Feed Required (kg)
    - Nutrient Breakdown: Protein (kg), Calcium (kg), Energy/Carbs (kg), Fiber (kg)
    - Spoilage Warning
    - Stage-Transition Reminder
13. **END**
