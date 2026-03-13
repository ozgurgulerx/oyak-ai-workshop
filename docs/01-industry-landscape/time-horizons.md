# AI Time Horizons: What's Working Now and What's Coming

A practical timeline for AI in heavy industry, based on actual deployment evidence from global competitors and consultancy analysis. Each tier reflects real-world maturity, not vendor promises.

---

## Working Now: Proven ROI, Multiple Deployments

These capabilities have been deployed by multiple companies, with documented business impact and repeatable results. They are the foundation of any serious AI program.

| Capability                                                | Evidence                                                                                                      | Typical ROI                               |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **Predictive maintenance on critical rotating equipment** | All 6 competitors; Vale at 60% of fleet across 15 operations; Tata AMDC delivering 20% downtime reduction     | 10-25% reduction in unplanned downtime    |
| **Surface defect CV**                                     | ArcelorMittal SST (50%+ improvement, 4 plants); POSCO Smart Task (97-99.99% accuracy); thyssenkrupp Andernach | 30-50%+ defect detection improvement      |
| **Production scheduling optimization**                    | ArcelorMittal ACO (~$1M/yr per line); Tata; Nippon Steel                                                      | $0.5-2M/yr per production line            |
| **Energy dashboards + basic optimization**                | Multiple companies; consultancy data shows 10-15% energy reduction from AI-controlled processes               | 5-15% energy cost reduction               |
| **Safety CV (PPE, zone intrusion)**                       | Tata Suraksha (100K+ workers); Vale geotechnical monitoring (4 centres, R$9B investment)                      | Incident reduction, regulatory compliance |
| **Autonomous haulage (mining)**                           | Vale (90+ trucks, Brucutu fully autonomous since 2019); Rio Tinto, BHP in Australia                           | 15-30% productivity improvement           |

!!! success "Start Here"
If you are beginning an AI program, these six capabilities have the strongest evidence base. Predictive maintenance and surface defect CV are the most common starting points because they have clear metrics, available data, and proven technology stacks.

---

## Scaling Now: Proven at 1-2 Sites, Actively Scaling

These capabilities have been proven at one or two sites and are being actively expanded across enterprises. They represent the current frontier of scaling.

| Capability                                                 | Evidence                                                                                                      | Scaling Challenge                                           |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Blast furnace digital twins**                            | Tata (2.5% coke rate reduction); POSCO (National Core Technology); Nippon Steel (60+ years modeling heritage) | Each BF is unique; models require site-specific calibration |
| **Enterprise AI platforms**                                | Nippon Steel NS-DIG; POSCO PosFrame; ArcelorMittal ARTHUR/Dashiell                                            | Organizational adoption, not technology                     |
| **Integrated remote operations**                           | Tata iROC (15+ plants) -- the only one at true enterprise scale                                               | Requires organizational restructuring, not just dashboards  |
| **AI-powered quality prediction (upstream to downstream)** | ArcelorMittal SST (4 plants, scaling); POSCO CGL                                                              | Deep integration with process control systems               |
| **Fleet-wide predictive maintenance**                      | Vale (60% of fleet, 15 operations); Tata AMDC (scaling)                                                       | Data standardization across equipment variants and ages     |

!!! info "The Scaling Gap"
The gap between "proven at 1-2 sites" and "deployed enterprise-wide" is where most AI programs fail. The technology works; the challenges are data standardization across sites, organizational change management, and sustained investment over 2-3 years of scaling.

---

## 3-5 Years: Piloting Now, Credible Path to Production

These capabilities are in active pilot or early development at leading companies. They are technically feasible but not yet proven at production scale.

| Capability                                     | Evidence                                                                                                      | Key Uncertainty                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **GenAI copilots for operators and engineers** | POSCO PLC Co-Pilot; Sandvik Manufacturing Copilot (~30% productivity); Textron Aviation maintenance assistant | Reliability and trust in safety-critical environments            |
| **AI for EAF/DRI optimization**                | Tata ADAPT-EAF (development stage); critical for decarbonization                                              | Limited EAF operational data compared to BF; process variability |
| **Scrap composition AI**                       | No clear leader; emerging as EAF steelmaking grows                                                            | Sensor technology for real-time scrap analysis still maturing    |
| **Autonomous yard logistics (steel)**          | ArcelorMittal Yard Optimization Brain (IDC award); thyssenkrupp CC4 automated slab yard                       | Confined-space autonomy different from open-pit mining           |
| **Cross-enterprise digital thread**            | Microsoft thesis; Nippon Steel platform approach; no one has achieved this end-to-end                         | Requires unprecedented IT/OT/engineering data integration        |

!!! note "The GenAI Timeline"
GenAI copilots for operators are the most discussed capability in this tier. Realistic production deployment: **2027-2028** for knowledge-retrieval copilots (querying manuals, procedures, historical data). Real-time operational copilots that recommend process adjustments are further out.

---

## 5-10 Years: Research Stage, Speculative

These capabilities are in research or very early exploration. They may become transformative, but planning and investment decisions should not depend on them.

| Capability                                     | Evidence                                                                                | Reality Check                                                                                          |
| ---------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Fully autonomous steelmaking sub-processes** | No company has achieved this; Vale's autonomous mining is the closest analogy           | Steel plant environments (heat, complexity, variability) are far harder than mining haulage            |
| **Manufacturing LLMs**                         | No steel-specific LLMs exist; Tata-OpenAI partnership may produce domain-adapted models | General LLMs lack the precision and reliability required for process control                           |
| **Humanoid robots in plants**                  | POSCO Persona AI investment ($3M); Boston Dynamics Spot for inspection                  | Heat, dust, electromagnetic interference make steel plants among the hardest environments for robotics |
| **Quantum optimization at production scale**   | Nippon Steel quantum scheduling research; IBM/Google quantum roadmaps                   | Current quantum hardware cannot outperform classical methods for manufacturing-scale problems          |

!!! warning "Planning Guidance"
Do not build your 3-year AI roadmap around any capability in this tier. Monitor these developments, allocate small research budgets if appropriate, but do not depend on them for business outcomes. The companies that win in heavy industry AI are the ones that execute brilliantly on proven capabilities, not the ones that chase the frontier.

---

## Summary: The Maturity Ladder

```
                        5-10 YEARS
                     ┌─────────────────┐
                     │  Autonomous sub- │
                     │  processes, mfg  │
                     │  LLMs, humanoid  │
                     │  robots, quantum │
                   ┌─┴─────────────────┴─┐
                   │     3-5 YEARS        │
                   │  GenAI copilots,     │
                   │  EAF/DRI AI, scrap   │
                   │  AI, digital thread  │
                 ┌─┴─────────────────────┴─┐
                 │     SCALING NOW          │
                 │  BF digital twins,      │
                 │  enterprise platforms,   │
                 │  integrated remote ops,  │
                 │  fleet-wide PdM         │
               ┌─┴─────────────────────────┴─┐
               │     WORKING NOW              │
               │  PdM, surface CV, scheduling,│
               │  energy optimization, safety │
               │  CV, autonomous haulage      │
               └─────────────────────────────┘
```

!!! abstract "The Key Principle"
**Master each tier before reaching for the next.** The companies with the strongest AI programs (Tata, Nippon Steel, Vale) all built solid foundations in the "Working Now" tier before expanding. The companies stuck in pilot purgatory are the ones that tried to skip tiers.
