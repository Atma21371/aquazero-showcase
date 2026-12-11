# AquaZero

**Sustainable AI data centres that give back to their neighbours.**

AI is being built in data centres, and data centres are being built next to people. AquaZero is an early-stage startup working on a simple idea: an AI data centre should leave its neighbourhood better off. Its waste heat can warm the homes, hostels, greenhouses and hospitals around it instead of being thrown into the sky, and it can stop competing with local families and farms for water.

We start with software. AquaZero is a **live digital twin of a liquid-cooled AI hall**: operators can see, minute by minute, how much electricity the hall draws, how hot every node runs, how much heat could go to the community next door, and how much water closed-loop cooling saves against an evaporative baseline. Physics is checked for energy conservation on every step.

🔗 **Live demo:** https://aquazero.streamlit.app  
🧪 **Status:** working proof of concept with simulated data, built and verified end to end

> Every number in the demo is a simulated estimate from a simplified physics model, not measurements from a real facility. If the app has been idle, it may take a moment to wake up.

![AquaZero live operations console](screenshots/01-live-operations-nominal.jpg)

| 16 | 99 | ≤ 10⁻⁶ kW | ₹0 |
|:---:|:---:|:---:|:---:|
| GPU/CPU nodes in 4 simulated racks | automated tests passing | energy-balance error on every simulation step | infrastructure cost: open-source stack, free hosting |

---

## The problem

**AI's appetite for power is growing fast.** The International Energy Agency estimates data centres used about 415 TWh of electricity in 2024, around 1.5% of the world's total, and projects this to more than double to about 945 TWh by 2030, slightly more than all of Japan uses today. A typical AI-focused data centre already draws as much electricity as 100,000 households. [1]

**Almost all of that electricity becomes heat, and most of it is wasted.** In Europe, only 8% of data centres have heat-recovery systems, yet the European Commission estimates that reusing around half of European data centres' waste heat would cover the heating demand of four million households. [2][3]

**Cooling competes with neighbours for water.** Lawrence Berkeley National Laboratory estimated US data centres consumed about 64 billion litres of water directly for cooling in 2023, with the figure possibly doubling or more by 2028. A single 1 MW facility using direct evaporative cooling can consume more than 25 million litres a year. [4][5]

**The cost lands locally.** Data centres cluster in a few places. The households, farms and businesses around them share the same grid and the same water, but rarely share the benefits.

**Regulation is catching up.** Under the EU Energy Efficiency Directive, data centres above 1 MW must use their waste heat or show that it isn't technically or economically feasible. [6] Operators will need tools to plan and prove it.

## Our vision: the data centre as a good neighbour

| Today, a typical AI hall… | An AquaZero-designed hall… |
|---|---|
| vents its heat into the air | sends useful warm water to neighbouring homes, hostels, greenhouses and laundries |
| evaporates fresh water to stay cool | runs a closed liquid loop and leaves that water in the local supply |
| reports a single efficiency number | shows energy, heat reuse and water openly, so councils and communities can see the impact |
| is planned on spreadsheets | is planned and run on a physics-checked digital twin |

## What AquaZero does today

### ⚡ Live operations console
A real-time view of a 4-rack, 16-node AI hall. KPIs, a rack thermal map and the cooling plant all come from one coherent sensor readout per tick, so the numbers always agree with each other. Hover or tab onto any node for its temperature, allocated coolant flow and power.

![Rack thermal map with node tooltip](screenshots/05-rack-map-node-tooltip.jpg)

### 🔥 Stress-testing the hall: AI training spikes and equipment faults
One click jumps GPU load from 40% to 95%. Temperatures climb with real thermal inertia, warnings fire at 75 °C, and a pump fault drives the hall critical, with trend-based thermal-runaway alerts and plain-language remediation hints.

<p>
  <img src="screenshots/02-ai-training-spike-warning.jpg" width="49%" alt="AI training spike raising a rack warning">
  <img src="screenshots/03-pump-fault-critical.jpg" width="49%" alt="Pump fault driving every rack critical">
</p>

### 🧊 Auto-cooling that spends only the energy it needs
A damped controller with a deadband and slew-rate limits ramps the pump and dry-cooler fan smoothly, settles the hall below its warning limit, and avoids running fans flat out.

![Auto-cooling recovering from a training spike](screenshots/04-auto-cooling-recovery.jpg)

### ♨️ Heat for the community, electricity from what's left
Warm coolant is routed first to an **external heat demand**, representing the neighbouring homes, greenhouses or district-heating loop. The heat delivered is capped by what the community actually needs, and the model knows the water can't be cooled below the outside air. Leftover heat can drive an **ORC generator** whose efficiency is honestly capped at half the theoretical Carnot limit, so it never promises more electricity than physics allows.

### 💧 Water and energy accounting with no greenwashing
Every kWh is integrated exactly, and the twin reports a Modelled PUE, an energy-reuse metric (ERE) that credits only heat actually delivered, and four-part water accounting: evaporative baseline, closed-loop use, water avoided, and the impacts the model deliberately leaves out. It never makes a blanket "zero-water" claim.

![Cumulative energy, water accounting and model boundaries](screenshots/07-energy-water-and-model-boundaries.jpg)

### 🧮 Physics you can audit
A live calculation sheet substitutes current values into every equation: server and coolant-loop energy balances, coolant transport, the reuse floor, the Carnot clamp, ORC auxiliary power, dry-cooler scaling and the facility's electrical balance. Each one visibly adds up.

![Live calculation sheet](screenshots/06-live-calculation-sheet.jpg)

### What the simulated demo hall shows

| | Nominal (40% GPU) | AI training spike (95% GPU) |
|---|---|---|
| IT power | ~83 kW | ~146 kW |
| Heat delivered to neighbouring demand | 30 kW, continuously | 30 kW, continuously |
| Modelled PUE (excludes room HVAC, UPS and lighting) | ~1.02 | ~1.02 |
| Evaporative water avoided vs. a 1.8 L/kWh baseline | ~147 L/hr | ~260 L/hr |

*Simulated estimates from the demo's default settings; real sites will differ.*

---

## How it's built

| | |
|---|---|
| **App** | Python, Streamlit, Plotly; dark operations-console UI with no external CDN assets |
| **Physics engine** | Two-stage lumped thermal model (16 nodes plus the coolant loop) with an exact First-Law balance at both stages; adaptive time steps bounded by the coupled system's Jacobian, so it stays stable at 30× speed |
| **Energy and water** | Carnot-bounded ORC, ambient-aware heat reuse, double-count-free electrical accounting, four-part water accounting |
| **Reliability** | Every simulation tick is a transaction: if any check fails, everything is rolled back, and the operator sees a clear message instead of a crash |
| **Hosting** | Streamlit Community Cloud (free); also runs fully offline on a Windows laptop |

**Verified, not just demoed:** 99 automated tests pass, including 11 core physics tests (conservation, stability, convergence, accounting, controller behaviour), physics regression tests, and end-to-end tests that drive the full app through 16 operator scenarios: heatwaves, sudden ambient jumps, pump and fan failures, full load, zero demand, long soak runs and forced numerical faults. The app also went through two adversarial QA audits, and every defect found was fixed with a test to stop it coming back.

## Honest about its limits

AquaZero today is a simulation, not a building-management system. It assumes all IT electricity becomes heat, treats room air as a fixed-temperature boundary (room HVAC energy is excluded from PUE), leaves out UPS losses and heat-exchanger approach temperatures, models the ORC condenser as ideal, and does not model GPU throttling. Every one of these is listed inside the app, next to the numbers it affects.

## Built with Claude

I built AquaZero with Claude as my engineering partner. Starting from a detailed specification, Claude wrote the physics engine, simulator, test suite and dashboard. It ran the tests after every change, and worked directly on the project folder on my Windows PC. We then ran two adversarial audits together: Claude played QA engineer and data-centre operator, found real defects (including a mixed-tick display issue and an ambient-temperature edge case that froze the simulation), fixed them, and added regression tests. Claude also helped redesign the interface into a professional operations console and prepared the deployment.

## Roadmap

| When | What happens |
|---|---|
| **Done** | Physics-verified digital twin, live at aquazero.streamlit.app |
| **Next 3 months** | Calibrate the model with real telemetry from a campus server room; add the energy and heat-flow Sankey diagram and CSV/report exports |
| **3–6 months** | Feasibility studies with data-centre operators: how much heat a real hall can send to which neighbours, and how much water a closed loop would save at that site |
| **6–12 months** | First pilot pairing a data centre with a nearby heat user (a greenhouse, hostel, hospital laundry or district-heating loop), plus a public community dashboard showing energy, heat shared and water saved |

## About this repository

This is a **showcase repository**: it holds the project overview and screenshots. AquaZero's source code is kept private for now. To see the product, [try the live demo](https://aquazero.streamlit.app).

## Sources

1. International Energy Agency, *Energy and AI* (2025): [Energy demand from AI](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai) and [Executive summary](https://www.iea.org/reports/energy-and-ai/executive-summary)
2. Jones Day, [Green Data Centers: Pioneering Energy Efficiency and Sustainability in the EU](https://www.jonesday.com/de/insights/2026/06/green-data-centers-pioneering-energy-efficiency-and-sustainability-in-the-eu) (2026), citing an October 2025 EU assessment of data-centre energy performance
3. European Commission, [Making data centres energy efficient thanks to a new EU rating system](https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en) (21 September 2026)
4. Lawrence Berkeley National Laboratory 2024 report, as reported by [Fast Company](https://www.fastcompany.com/91388269/google-meta-water-use-data-centers-research)
5. BSI, [Water security and data centers](https://www.bsigroup.com/siteassets/pdf/en/insights-and-media/insights/white-papers/gl-grp-cross-thght-nss-sus-nsp-mp-tfc_watersecuritydatacenters-1225.pdf) (white paper)
6. Covington, [The EU's Energy Efficiency Directive and its impact on datacenters](https://www.cov.com/-/media/files/corporate/publications/2025/04/the-eus-energy-efficiency-directive-and-its-impact-on-datacenters.pdf) (2025)

## About the builder

**Soumargha Mukherjee**, solo founder and developer. B.Tech CSE student at Haldia Institute of Technology, also pursuing IIT Madras's BS in Data Science and Applications.  
[LinkedIn](https://www.linkedin.com/in/soumargha-mukherjee-97ab76317) · [GitHub](https://github.com/Atma21371)

---

© 2026 Soumargha Mukherjee. All rights reserved. Screenshots and text in this repository may not be reused without permission.
