# Workforce Enablement

## Description

Workforce enablement addresses the human side of AI transformation — building the skills, culture, and organisational capabilities needed to develop, deploy, and sustain AI solutions. In heavy industry, where domain expertise is critical and the workforce skews older and less digitally native, workforce enablement is not a support function but a strategic prerequisite for every other AI use case.

Key sub-domains include:

- **Data literacy** — Building foundational data skills across the workforce so that engineers, operators, and managers can interpret data, understand AI outputs, and make data-driven decisions
- **Analytics upskilling** — Training technical staff to build their own analyses, dashboards, and simple ML models using low-code/no-code platforms
- **Copilot rollout** — Systematic deployment of AI assistants (Microsoft 365 Copilot, domain-specific copilots) with change management and adoption tracking
- **Talent pipeline** — Building and sustaining a pipeline of data scientists, ML engineers, and AI-savvy domain experts through hiring, university partnerships, and internal development

---

## AI Techniques

| Technique                           | Application                                                                            | Maturity         |
| ----------------------------------- | -------------------------------------------------------------------------------------- | ---------------- |
| **AI-assisted learning platforms**  | Personalised training paths, adaptive assessments, knowledge gap identification        | Production-grade |
| **Citizen analytics (low-code ML)** | Power Platform, Azure ML AutoML for domain experts to build models without coding      | Production-grade |
| **AI pair programming**             | GitHub Copilot for developer productivity; Copilot Studio for business app development | Production-grade |
| **Simulation-based training**       | Digital twin-based training environments for operators and maintenance staff           | Emerging         |
| **Skills gap analytics**            | ML-based analysis of workforce skills inventory vs future requirements                 | Growing adoption |
| **Knowledge extraction**            | GenAI-assisted capture of expert knowledge for training materials and SOPs             | Emerging         |

!!! info "The 1-9-90 Rule"
In most organisations, approximately 1% of the workforce will be AI/ML specialists (data scientists, ML engineers), 9% will be power users (citizen data scientists, analytics engineers), and 90% will be AI consumers (using AI-powered tools and copilots). Workforce enablement must address all three tiers.

---

## Data Requirements & Sensors

| Data Type             | Sources                               | Frequency         | Notes                                                |
| --------------------- | ------------------------------------- | ----------------- | ---------------------------------------------------- |
| Skills inventory      | HR systems, learning management       | Quarterly         | Current skills vs target state                       |
| Training completion   | LMS (Learning Management System)      | Per course/module | Completion rates, assessment scores                  |
| Tool adoption metrics | M365 admin, Power Platform analytics  | Weekly/monthly    | Copilot usage, Power BI adoption, Power Apps created |
| Productivity metrics  | Project tracking, operational KPIs    | Monthly           | Before/after AI tool deployment                      |
| Employee feedback     | Surveys, interviews                   | Quarterly         | Satisfaction, confidence with AI tools               |
| External benchmarks   | Industry reports, competitor analysis | Annual            | Peer company digital workforce maturity              |

---

## What Competitors Are Doing

### Nippon Steel — 1,000 Data Scientist Target

Nippon Steel has set an ambitious target of **1,000 employees with data science capabilities**, representing approximately **20% of office staff**. The company's employees have achieved **world #4 and #6 rankings on Kaggle**, demonstrating elite-level data science talent development within a traditional steel company. This is the gold standard for workforce enablement in the steel industry.

### Tata Steel — Analytics Academy

Tata Steel operates an internal **Analytics Academy** that provides structured training paths from data literacy through advanced analytics and ML. The academy combines classroom instruction with hands-on project work on real operational problems, creating a pipeline of analytically capable engineers and managers.

---

## Current State at OYAK

| Capability                                  | Status              | Gap                                              |
| ------------------------------------------- | ------------------- | ------------------------------------------------ |
| "Cevher Sensin" talent programme            | Active              | Broad talent initiative; not AI-specific         |
| Advanced Data Analytics capability building | Underway            | Scope and depth unclear; no ML engineering focus |
| Data literacy training                      | Launched            | Reach and depth unknown; likely office-focused   |
| METU career fair recruiting                 | Active              | University pipeline exists but not AI-targeted   |
| Data science team                           | **Not identified**  | No dedicated data science or ML engineering team |
| ML engineers                                | **None identified** | Critical gap for AI deployment and operations    |

!!! danger "Critical Gap"
OYAK has **no identified data science team and no ML engineers**. This is the most fundamental barrier to AI deployment. Without dedicated AI talent, OYAK will be entirely dependent on external vendors and consultants for every AI initiative — making sustained AI capability impossible. Nippon Steel's target of 1,000 data scientists should be the benchmark for ambition.

---

## Implementation Challenges

1. **Talent acquisition competition** — AI/ML talent is globally scarce and commands premium compensation; competing with tech companies and banks for data scientists in Turkey is difficult
2. **Retention risk** — Even if hired, AI talent may leave for better-compensated positions; creating a compelling work environment with interesting problems and modern tools is essential
3. **Domain expertise integration** — The most valuable AI team members understand both the technology and the steel/mining domain; this combination takes years to develop
4. **Cultural change** — Moving from experience-based to data-driven decision-making requires cultural transformation at all levels, from the shop floor to the boardroom
5. **Training at scale** — Reaching 15,000+ employees across multiple sites with meaningful data literacy training requires a structured, multi-year programme
6. **Measuring impact** — Quantifying the ROI of workforce enablement is difficult; leading indicators (training completion, tool adoption) must be tracked alongside lagging indicators (productivity, innovation)

---

## Expected KPIs

| KPI                                        | Baseline          | Target (3 years)                           | Benchmark                                  |
| ------------------------------------------ | ----------------- | ------------------------------------------ | ------------------------------------------ |
| Employees with data literacy certification | Near zero         | 30%+ of office staff                       | Nippon Steel: 20% with data science skills |
| Citizen analytics creators                 | Unknown           | 200+ active Power BI / Power Apps users    | —                                          |
| Dedicated AI/ML team size                  | 0 identified      | 20-30 specialists                          | Industry: 1-2% of engineering staff        |
| Copilot adoption rate                      | Office pilot only | 50%+ of eligible users                     | Microsoft benchmark: 70% within 6 months   |
| Time-to-competency (new hires)             | Current months    | 30% reduction                              | Sandvik: ~30% productivity improvement     |
| Internal Kaggle/competition participation  | None              | Annual AI hackathon with 100+ participants | Nippon Steel: Kaggle world top 10          |

---

## Microsoft Technology Mapping

| Component               | Azure Service                                             | Role                                                                            |
| ----------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------- |
| AI-powered productivity | **Microsoft 365 Copilot**                                 | AI assistance in Word, Excel, PowerPoint, Outlook, Teams for all office workers |
| Citizen analytics       | **Power Platform (Power BI, Power Apps, Power Automate)** | Low-code tools for domain experts to build their own analytics and applications |
| Learning platform       | **Viva Learning**                                         | Curated AI/data literacy learning paths integrated into the flow of work        |
| Developer productivity  | **GitHub Copilot**                                        | AI pair programming for software developers and data engineers                  |
| Custom copilot building | **Copilot Studio**                                        | Business users build domain-specific copilots without coding                    |
| Skills analytics        | **Viva Insights + Viva Skills**                           | Track skill development, adoption metrics, and productivity impact              |
| Community of practice   | **Microsoft Teams**                                       | AI/analytics community channels, knowledge sharing, best practice exchange      |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                                                | Expected Impact                                                       |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | M365 Copilot rollout to 500+ users; Power BI training for 100+ engineers; hire first 5 AI/ML specialists  | 20% productivity gain for Copilot users; data-driven culture seed     |
| :material-chart-line: **Scale Win** (6-18 months)            | Data literacy programme for 2,000+ employees; citizen analytics programme; AI team scaled to 15-20        | 200+ citizen analysts; first internally-built AI models in production |
| :material-rocket-launch: **Transformational** (18-36 months) | AI-native workforce culture; 30+ AI specialists; annual AI hackathon; university AI research partnerships | Self-sustaining AI capability; internally-driven innovation pipeline  |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Building the AI Team"
OYAK has no identified data science team. What is the right team structure — centralised AI team, embedded data scientists in each plant, or a hybrid model? How many AI/ML specialists does OYAK need in the first 12 months, and where should they sit organisationally?

!!! question "Discussion 2: Data Literacy at Scale"
Nippon Steel targets 20% of office staff with data science skills. What is a realistic data literacy target for OYAK in 3 years? Should the programme focus on office staff first, or should it extend to shop-floor operators and maintenance technicians? What role does M365 Copilot play in democratising AI access?

!!! question "Discussion 3: Retaining AI Talent"
AI talent is scarce and mobile. Beyond competitive compensation, what can OYAK offer that tech companies cannot? Unique industrial problems? Impact at scale? Stability? How do competitors like Nippon Steel (Kaggle world rankings) create a compelling proposition for data scientists in a steel company?
