# Orbit Rescue Guard | ASTROVA-22

SpaceTech decision-support web prototype built for the **3rd BSCF National Astronomy Camp 2026** (Secondary Group — Track A).

## Overview
Orbit Rescue Guard is an educational decision-support interface designed to help a night-shift satellite operator interpret Conjunction Data Messages (**CDM-2026-884**) for **Meghna-Sat 1** (active Earth-observation satellite at 540 km altitude in Low Earth Orbit, ~7.5 km/s) against dead rocket fragment **SL-16 DEB** (~0.4 m, uncontrollable).

The tool brings together:
- **Alert & Risk Evaluation:** Compares predicted miss distance (420 m), combined position uncertainty (±650 m), and collision probability ($P_c = 8.5 \times 10^{-4}$, roughly 1 in 1,175—above NASA's $10^{-4}$ maneuver-planning threshold).
- **Operational Timing & Mission Context:** Accounts for the next fresh radar update (5 hours), burn upload deadline (at least 12 hours before TCA / 14 hours from now), remaining fuel (18%, where one avoidance burn reduces total mission life by ~2 months), and the scheduled coastal flood-mapping pass over southern Bangladesh in 18 hours.
- **Interactive Exploration:** Includes scenario controls/decision logic, orbital visualization, and a close-approach relative-motion demonstration.

## How to Run Locally
1. Clone or download this repository to your computer or device.
2. Open `index.html` in any modern web browser (such as Chrome, Edge, Firefox, or Safari).
3. No build step, package installation, or paid hosting is required to run the local prototype.

## Key Assumptions & Limitations
- Uses simplified threshold logic, illustrative parameters, and synthetic/simulated timing for educational demonstration.
- Not connected to live radar networks, official orbital ephemeris, or real spacecraft command systems, and does not provide operational maneuver instructions.

## AI & Tool Disclosure
- **Tools used:** [HTML/CSS/JavaScript, code editor, and AI assistance tools used]
- **Disclosure:** [State clearly what AI assisted with and confirm your work follows the camp guidelines]

## Team & Camp Details
- **Team Name:** [Your Team Name]
- **Event:** 3rd BSCF National Astronomy Camp 2026 — Secondary Group (Track A: Working Prototype)
- ## Prototype Notes
This web prototype is built for educational decision-support and demonstration purposes for **CDM-2026-884** (**Meghna-Sat 1** vs. **SL-16 DEB**), and does not represent live operational spacecraft commands.
