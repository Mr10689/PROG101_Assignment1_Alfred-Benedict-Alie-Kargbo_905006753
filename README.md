# LayerMix SL
### Layer Feed & Mixing Planning System for Sierra Leone

**Course:** PROG101 — Principles of Programming Logic and Design  
**Institution:** Limkokwing University of Creative Technology, Sierra Leone  
**Lecturer:** Elijah Fullah  
**Author:** Alfred Benedict Alie Kargbo  
**Status:** Logical Design Only (No Source Code)

---

## Why I Chose This Problem
Growing up around poultry farming, you quickly learn that feed is where a farm either makes money or quietly loses it. For first-time layer farmers in Sierra Leone, most feeding decisions still happen by guesswork—eyeballing quantities, following what a neighbor used for a different flock size, or mixing weeks of feed at once to save time.

Without a simple planning system, three costly mistakes happen over and over:
- **Wrong feed stage at the wrong age:** Keeping birds on starter mash too long or switching to layer mash too early disrupts healthy growth and egg production.
- **Underfeeding or overfeeding:** Too little feed cuts production; too much gets wasted, trampled, or drives up the farm's biggest expense.
- **Spoiled batches:** Mixing too much feed at once in Sierra Leone's humid climate invites moisture, clumping, and mold—which can ruin an entire batch or sicken the flock.

## What LayerMix SL Does (The Logic)
This project designs a clear, step-by-step system that turns three everyday numbers into a reliable feeding plan:

**Inputs** (`bird count`, `age in weeks`, `mixing days`)  
→ **Validate** (catch zero, negative, or unrealistic numbers)  
→ **Match Stage** (Starter → Grower → Pre-Lay → Layer based on bird age)  
→ **Calculate Feed** (daily kg and total batch kg across the mixing period)  
→ **Warn & Protect** (spoilage alerts for long mixing durations and stage-transition reminders)

## Who It Helps & SDG Alignment
- **SDG 2 — Zero Hunger:** Eggs are one of the most affordable protein sources in Sierra Leone. Fewer feed mistakes mean steadier local egg supply.
- **SDG 8 — Decent Work & Economic Growth:** Protecting a beginner's feed budget helps small poultry farms survive their first cycle and grow into sustainable businesses.
- **Open Source & Digital Public Goods (DPG):** Keeping the feeding rules, constants, and logic open allows extension workers, student teams, and local cooperatives to inspect, improve, or adapt the system freely—including adding broiler modules in the future.

## Repository Structure
- `README.md` — Project overview and problem context
- `docs/` — Problem analysis, rationale, and SDG/OSS/DPG notes
- `algorithms/` — Step-by-step numbered algorithm
- `pseudocode/` — Structured pseudocode and modular logic
- `flowcharts/` — System diagrams (diagrams.net / Mermaid / Flowgorithm)
- `screenshots/` — GitHub progress evidence for submission

## License
This project is licensed under the **MIT License** — see the `LICENSE` file for details. Open licensing allows farmers, extension workers, and students in Sierra Leone to freely reuse and adapt the logic.

---
*Note: Per PROG101 requirements, this repository documents computational thinking and logical design only—no programming source code is included.*
