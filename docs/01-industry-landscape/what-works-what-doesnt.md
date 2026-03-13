# What Works, What Doesn't, and What's Next

Surveying six global competitors reveals clear patterns in what AI capabilities are table stakes, what is genuinely rare, what is overhyped, and what truly differentiates.

---

## Table Stakes: Everyone Has This

These capabilities are deployed by most or all of the six competitors profiled. They are necessary but not sufficient for competitive advantage.

| Capability                                    | Who Has It                                                   | Status           |
| --------------------------------------------- | ------------------------------------------------------------ | ---------------- |
| Predictive maintenance for critical equipment | All 6 companies                                              | Proven, scaled   |
| Computer vision for surface defects           | ArcelorMittal, Tata, POSCO, thyssenkrupp, Nippon             | Proven, scaled   |
| Enterprise data platform                      | All 6 (ARTHUR, iROC, PosFrame, tera, NS-DIG, Vale AI Center) | Varying maturity |
| Blast furnace digital twin / monitoring       | ArcelorMittal, Tata, POSCO, Nippon                           | Proven           |
| Production scheduling optimization            | ArcelorMittal (ACO), Tata, POSCO, Nippon                     | Proven           |

!!! note "Implication"
If you don't have these five capabilities deployed or in active development, you are behind the industry baseline -- not the frontier.

---

## Genuinely Rare at Enterprise Scale

These capabilities exist at only 1-2 companies and represent real competitive differentiation.

### Integrated Remote Operations Centers

- **Only Tata Steel** operates integrated remote operations at scale (iROC across **15+ plants**)
- Other companies have control rooms and dashboards, but none have the cross-plant, cross-function integration that iROC provides
- This is an organizational achievement as much as a technical one

### Real-Time Quality Optimization Adjusting Process Parameters

- **ArcelorMittal SST** (50%+ defect improvement at 4 German plants) and **POSCO CGL** adjust process parameters in real time based on quality predictions
- Most companies detect defects after the fact; these systems prevent them by adjusting upstream process variables
- Requires deep integration between quality models and process control systems

### Enterprise AI Platforms with Standardized Pipelines

- **Nippon Steel NS-DIG** and **POSCO PosFrame** are the only true enterprise AI platforms with standardized model development, deployment, and monitoring pipelines
- Most other companies deploy models as individual projects with bespoke infrastructure
- Platform approaches enable 10x faster deployment of new use cases

### Autonomous Mining at Commercial Scale

- **Vale** leads with 90+ autonomous trucks and Brucutu fully autonomous since 2019
- No steelmaker has achieved comparable autonomy in any production process
- The economics compound: autonomous operations improve continuously without shift changes, fatigue, or turnover

---

## Overhyped: Don't Believe the Marketing

!!! danger "GenAI for Operations"
Every company mentions generative AI. **Nobody has scaled it for operations.** POSCO's PLC Co-Pilot and Agentee are the furthest along, and they are still in pilot. GenAI is transforming knowledge work (documentation, code generation, search) but has not yet proven itself for real-time operational decision-making in heavy industry.

!!! danger "Autonomous Steelworks"
The phrase "autonomous steelworks" appears in marketing materials from multiple companies. **No steelworks operates autonomously.** Even Vale's autonomous mining -- the most advanced example -- is autonomous haulage within a human-managed mine. Fully autonomous production processes in steel are 10+ years away.

!!! danger "Quantum Computing for Production"
Nippon Steel is exploring quantum computing for scheduling optimization. This is legitimate **research**, but quantum computing is not delivering production value in any manufacturing environment today. Realistic timeline: 5-10 years for hybrid quantum-classical optimization to match or exceed classical methods.

!!! danger "Humanoid Robots in Plants"
POSCO's $3M investment in Persona AI humanoid robots is a frontier bet. Humanoid robots that can operate reliably in steel plant environments (heat, dust, electromagnetic interference) are **3-5 years away** at minimum. Interesting to watch, not to plan around.

---

## What Truly Differentiates

!!! success "Integration Depth, Not AI Novelty"
The truly differentiating factor across all six companies is **integration depth** -- how deeply AI is embedded into actual production processes, decision flows, and organizational routines. The algorithms are often similar; the difference is in the plumbing.

**Evidence:**

- **Tata Steel iROC** -- differentiated not because of better ML models but because it integrates data from 15+ plants into a single operational view that drives real-time decisions
- **ArcelorMittal SST** -- 50%+ defect improvement not because of a novel neural network architecture but because the quality AI is deeply integrated into process control, adjusting parameters in real time
- **Vale autonomous economics** -- the value compounds because autonomy is deeply integrated into mine planning, fleet management, and maintenance scheduling, not just truck driving

The companies that win are not the ones with the best data scientists. They are the ones that connect AI outputs to operational actions with the fewest handoffs and the shortest feedback loops.

---

## What Matters in the Next 3-5 Years

| Capability                                                  | Why It Matters                                                                                                                                          | Who's Leading                                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **AI for EAF/DRI optimization**                             | The steel industry's decarbonization pathway runs through EAF/DRI; optimizing these processes with AI is both environmentally and economically critical | Tata (ADAPT-EAF), early stage everywhere                          |
| **Scrap composition AI**                                    | As EAF steelmaking grows, understanding and optimizing scrap composition becomes a key cost and quality lever                                           | No clear leader; emerging opportunity                             |
| **GenAI copilots for operators**                            | Natural-language interfaces for querying procedures, manuals, and historical data; realistic deployment 2027-2028                                       | POSCO (PLC Co-Pilot), Sandvik (Microsoft), all early              |
| **Integrated planning/scheduling/procurement optimization** | Moving from optimizing individual processes to optimizing the entire value chain end-to-end                                                             | Nippon Steel (raw material optimizer), ArcelorMittal (ACO), early |
