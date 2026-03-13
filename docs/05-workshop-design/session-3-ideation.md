# Session 3: Use-Case Ideation & Prioritisation (13:00–15:00)

## Objective

Generate, evaluate, and shortlist the most impactful AI use cases for OYAK Maden Metalürji — moving from broad possibility to focused action.

!!! abstract "Key Question"
_"Which AI use cases will deliver the most value for OYAK, and which should we pursue first?"_

## Duration

**120 minutes**

## Session Flow

### 1. Framing: "Start with the Value Chain, Not the Technology" (10 min)

Set the ideation ground rules:

- **Don't start with** _"What can AI do?"_
- **Start with** _"Where does value leak in our operations?"_

Introduce the use-case taxonomy:

```
Sense → Predict → Decide → Act → Learn
```

| Stage       | Description                          | Example                                          |
| ----------- | ------------------------------------ | ------------------------------------------------ |
| **Sense**   | Capture data from the physical world | CV surface inspection, IoT sensor networks       |
| **Predict** | Forecast what will happen next       | Equipment failure prediction, demand forecasting |
| **Decide**  | Recommend or automate decisions      | Production scheduling, quality disposition       |
| **Act**     | Execute autonomously                 | Autonomous trucks, unmanned cranes               |
| **Learn**   | Improve continuously from outcomes   | Self-tuning models, knowledge capture            |

### 2. Divergent Ideation: Table Exercise (30 min)

Each table is assigned a **value-chain segment** and generates use cases:

!!! info "Table Assignments"

    | Table | Value-Chain Segment | Participants |
    |-------|-------------------|-------------|
    | **Table 1** | Ironmaking + Steelmaking | Erdemir/İsdemir ops leaders |
    | **Table 2** | Rolling + Quality | Erdemir/İsdemir quality + R&D |
    | **Table 3** | Maintenance + Energy | Maintenance + sustainability leaders |
    | **Table 4** | Mining + Logistics | Ermaden + Ersem leaders |
    | **Table 5** | Planning + Supply Chain + Workforce | IT + HR + Finance |

**Instructions:**

1. Each table gets **5 use-case canvas templates** (printed A3)
2. Generate **3–5 use cases** per table using the [Use-Case Canvas](templates/use-case-canvas.md)
3. Reference the **12 use-case deep-dives** from this kit for inspiration
4. Be specific — _"Predictive maintenance for Erdemir hot strip mill work rolls"_ not just _"Predictive maintenance"_
5. One person per table acts as **scribe**, one as **timekeeper**

### 3. Gallery Walk (15 min)

Tables present their top use cases to the full group:

- Each table gets **2 minutes** to present their best 2 use cases
- Other participants **listen and note** connections or overlaps
- Facilitator captures common themes on a flipchart
- No critique at this stage — just understanding

### 4. Break / Dot-Voting Setup (10 min)

During the break:

- Facilitator arranges all use-case canvases on the wall
- Sets up the [Prioritisation Matrix](templates/prioritisation-matrix.md) poster
- Distributes dot stickers to each participant

### 5. Prioritisation Exercise (30 min)

Plot all use cases on the **Impact vs Feasibility** matrix:

- Each participant receives:
  - **5 red dots** = Business Impact votes
  - **5 blue dots** = Implementation Feasibility votes
- Walk the wall and place dots on the use cases you rate highest
- **No lobbying** — individual assessment only
- After voting, facilitator counts totals and plots each use case on the matrix

!!! tip "Scoring Reference"
**Impact** (red dots): Financial potential, strategic alignment with İş'te Dönüşüm, safety improvement, competitive gap closure, number of companies benefiting.

    **Feasibility** (blue dots): Data readiness, technology maturity, organisational readiness, time-to-value, cost.

### 6. Converge: Identify Top Use Cases (15 min)

From the prioritisation matrix, identify the **top 5–8 use cases** that score highest on both dimensions:

- **Top-right quadrant** = "Do First" — these become the roadmap candidates
- Discuss any surprises or disagreements
- Confirm the shortlist with the group

### 7. Technology Quick-Check (10 min)

For each shortlisted use case, do a rapid sanity check against the Microsoft technology stack:

| Use Case               | Azure Service                   | Readiness |
| ---------------------- | ------------------------------- | --------- |
| CV quality inspection  | Azure AI Vision / Custom Vision | Proven    |
| Predictive maintenance | Azure ML / Fabric               | Proven    |
| Production scheduling  | Azure AI + custom optimisation  | Available |
| GenAI knowledge system | Azure OpenAI + AI Search        | Available |
| Digital twin           | Azure Digital Twins             | Available |
| Autonomous operations  | Azure IoT + Edge AI             | Emerging  |

!!! note "Purpose"
This isn't a technology deep-dive — it's a **feasibility sanity check**. Can this actually be built with available technology?

## Materials Needed

| Material                     | Format                          | Quantity                   |
| ---------------------------- | ------------------------------- | -------------------------- |
| Use-case canvas              | Printed A3                      | 5 per table (25 total)     |
| Prioritisation matrix poster | Printed A1 or large wall poster | 1                          |
| Dot stickers (red)           | Sticker sheet                   | 5 per participant          |
| Dot stickers (blue)          | Sticker sheet                   | 5 per participant          |
| Value-chain × company map    | Printed A3                      | 1 per table                |
| Use-case reference cards     | Printed A4, double-sided        | 12 cards per table         |
| Markers                      | Thick markers                   | 3 per table                |
| Blu-tack / tape              | For wall display                | Sufficient for 25 canvases |

## Facilitator Notes

!!! warning "Common Pitfalls" - **Technology-first thinking:** If a table starts with "We should use Azure Digital Twins," redirect them: _"What's the operational problem you'd solve with that?"_ - **Too vague:** Push for specificity. _"Which rolling mill? Which product? Which shift?"_ - **Too ambitious:** If someone proposes a 5-year moonshot as their first idea, acknowledge it and ask _"What's the first step that delivers value in 6 months?"_

- Post-lunch energy can be low — the ideation exercise itself is a good energiser because it's hands-on
- Walk between tables during the ideation phase. Ask probing questions. Don't let tables stall
- During dot-voting, **actively prevent group-think** — dots should be placed individually, not by table consensus
- If two use cases are nearly identical, merge them before plotting on the matrix
- Keep the technology quick-check fast — it's meant to flag obvious blockers, not design solutions

## Transition to Session 4

> _"We now have our priority use cases. In the final session, we'll sequence these into a realistic 3-year roadmap — and each of you will commit to a specific next step."_
