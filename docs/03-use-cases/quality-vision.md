# Quality & Vision

## Description

Quality and vision AI applies computer vision and machine learning to automate inspection, classify defects, predict quality outcomes, and reduce scrap in steel and mining operations. Surface defect detection on steel strip, plate, and long products is the most mature and widely deployed AI application in the steel industry, with every major producer investing heavily in this area.

Key sub-domains include:

- **Surface defect detection** — Real-time classification of scratches, scale, edge cracks, roll marks, and inclusions on steel surfaces using high-speed cameras and deep learning
- **Ore grade classification** — Using hyperspectral imaging or XRF sensors with ML to classify ore quality in real time at the mine face or on conveyor belts
- **Quality prediction** — Predicting final mechanical properties (tensile strength, elongation, hardness) from process parameters before lab testing is complete
- **Microstructure characterisation** — AI-based analysis of metallographic images to classify grain structure, phase composition, and inclusion morphology

---

## AI Techniques

| Technique                                 | Application                                                                   | Maturity               |
| ----------------------------------------- | ----------------------------------------------------------------------------- | ---------------------- |
| **CNNs (ResNet, EfficientNet)**           | Image classification of surface defects into categories                       | Production-grade       |
| **Object detection (YOLO, Faster R-CNN)** | Localise and classify multiple defects in a single image frame                | Production-grade       |
| **Vision transformers (ViT, Swin)**       | Higher accuracy on complex defect patterns; better generalisation             | Emerging in production |
| **Self-supervised learning**              | Pre-train on vast unlabelled inspection images; reduce labelling burden       | State-of-the-art       |
| **Active learning**                       | Prioritise ambiguous images for human labelling to maximise model improvement | Growing adoption       |
| **Generative models (GANs, diffusion)**   | Augment rare defect classes to balance training datasets                      | Research/production    |

!!! info "The Labelling Bottleneck"
Surface defect detection models require thousands of labelled images per defect class. Self-supervised pre-training and active learning dramatically reduce labelling effort — from tens of thousands to hundreds of examples for new defect types.

---

## Data Requirements & Sensors

| Data Type             | Sources                                         | Frequency              | Notes                                                      |
| --------------------- | ----------------------------------------------- | ---------------------- | ---------------------------------------------------------- |
| Surface images        | Line-scan cameras (CCD/CMOS), area-scan cameras | 1-10 kHz line rate     | Top + bottom surface; lighting is critical                 |
| Process context       | L1/L2 systems                                   | Per coil/billet        | Rolling speed, temperature, chemistry affects defect types |
| Quality labels        | Inspector classifications, customer claims      | Per defect/coil        | Ground truth for training; consistency is key              |
| Mechanical properties | Lab tensile testing, hardness                   | Per coil (delayed)     | For quality prediction models                              |
| Microstructure images | Optical/electron microscopy                     | Per sample (offline)   | High-resolution, requires metallographic preparation       |
| Hyperspectral data    | NIR/SWIR cameras (mining)                       | Continuous on conveyor | Ore grade, mineral identification                          |

!!! warning "Image Quality Matters More Than Model Architecture"
Most quality vision failures are caused by poor lighting, dirty optics, or inconsistent camera settings — not by model limitations. A robust imaging setup is worth more than the most sophisticated deep learning model.

---

## What Competitors Are Doing

### ArcelorMittal — SST (Smart Surface Technology)

ArcelorMittal's SST system has achieved **50%+ improvement in defect detection** and **20% reduction in trim scrap** at 4 plants. The system uses deep learning to classify surface defects in real time on hot strip mills, with automatic feedback to upstream processes to prevent recurrence. SST represents one of the most commercially successful AI deployments in the steel industry.

### Nippon Steel — Comprehensive Surface Inspection

Nippon Steel operates approximately **100 surface inspection systems** across all mill types (hot strip, cold strip, plate, pipe, bar). Their systems cover the full product range and have been refined over decades. The company combines traditional image processing with increasingly deep learning-based classification.

### POSCO — AI Defect Prediction

POSCO's AI-based defect prediction system, operating upstream of inspection, predicts which coils are likely to have defects based on process parameters. This proactive approach saves over **KRW 600 million/year** (approximately $450K/year) by enabling early intervention and reducing the number of coils that need detailed inspection.

---

## Current State at OYAK

| Capability                                           | Status                              | Gap                                           |
| ---------------------------------------------------- | ----------------------------------- | --------------------------------------------- |
| Cognex SmartView (Erdemir)                           | 5 systems deployed across lines     | Proprietary system; limited AI customisation  |
| ISRA/Parsytec (Erdemir)                              | Multiple lines covered              | Good baseline; opportunity for AI enhancement |
| Danieli IntelliGrind (Erdemir)                       | ~350K tpy grinding line with vision | Specific to grinding defects                  |
| AI surface defect detection (Isdemir)                | Live since 2020                     | Working system; expand to more lines          |
| AI image processing for microstructure (Erdemir R&D) | Active R&D programme                | Lab-scale; not yet in production              |

!!! success "OYAK Strength"
Quality vision is **OYAK's strongest AI area**. With Cognex, ISRA/Parsytec, and Danieli systems already deployed, plus a live AI defect detection system at Isdemir since 2020, the group has real production experience. The opportunity is to unify these systems under a common AI platform, extend coverage, and add predictive (upstream) quality models.

---

## Implementation Challenges

1. **Defect taxonomy standardisation** — Different plants and systems use different defect classification schemes; harmonisation is required for cross-plant learning
2. **Class imbalance** — Serious defects are rare; models must handle extreme class imbalance (99%+ normal images)
3. **Camera maintenance and calibration** — Harsh mill environments cause lens fouling, vibration, and alignment drift; automated calibration monitoring is essential
4. **Vendor lock-in** — Cognex and ISRA systems are proprietary; integrating custom AI models requires open APIs or parallel deployment
5. **Real-time throughput** — Hot strip mills run at 15-25 m/s; inference must complete in milliseconds per frame on GPU-equipped edge devices
6. **Linking defects to root causes** — Detecting a defect is valuable; linking it to the upstream process parameter that caused it (e.g., mould oscillation, roll wear) is transformational

---

## Expected KPIs

| KPI                     | Baseline              | Target                                | Benchmark                               |
| ----------------------- | --------------------- | ------------------------------------- | --------------------------------------- |
| Defect detection rate   | Current system recall | 95%+ recall, 90%+ precision           | ArcelorMittal SST: 50%+ improvement     |
| Scrap/downgrade rate    | Current %             | 15-25% reduction                      | ArcelorMittal: 20% trim scrap reduction |
| First-pass yield        | Current %             | 2-5 pp improvement                    | —                                       |
| Customer quality claims | Current claims/year   | 30-50% reduction                      | —                                       |
| Inspection labour       | Current FTE           | 50-70% reduction in manual inspection | —                                       |
| Time-to-quality-result  | Current hours (lab)   | Real-time prediction                  | POSCO: upstream prediction              |

---

## Microsoft Technology Mapping

| Component                   | Azure Service                     | Role                                                                     |
| --------------------------- | --------------------------------- | ------------------------------------------------------------------------ |
| Image inference at the edge | **Azure IoT Edge + NVIDIA GPU**   | Real-time defect classification on production lines                      |
| Model training              | **Azure Machine Learning**        | GPU-accelerated training, experiment tracking, model registry            |
| Vision AI services          | **Azure AI Vision (Custom)**      | Rapid prototyping of defect classifiers; transfer learning               |
| Image storage               | **Azure Blob Storage (hot/cool)** | Archive inspection images for retraining; lifecycle management           |
| Data integration            | **Microsoft Fabric**              | Combine image metadata with process/quality data for root cause analysis |
| Labelling workflow          | **Azure ML Data Labeling**        | Managed labelling projects with active learning prioritisation           |
| Reporting                   | **Power BI**                      | Quality dashboards, defect trend analysis, customer claim tracking       |

---

## Time-to-Value

| Horizon                                                      | Initiative                                                                                          | Expected Impact                                       |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| :material-clock-fast: **Quick Win** (3-6 months)             | Enhance Isdemir AI defect system with updated deep learning models; extend to one new line          | 15% defect detection improvement                      |
| :material-chart-line: **Scale Win** (6-18 months)            | Unified quality AI platform across Erdemir and Isdemir; upstream quality prediction models          | 20% scrap reduction, 30% fewer customer claims        |
| :material-rocket-launch: **Transformational** (18-36 months) | Closed-loop quality: defect detection triggers automatic root cause analysis and process correction | Near-zero quality escapes; self-correcting production |

---

## Workshop Discussion Prompts

!!! question "Discussion 1: Unifying Quality Vision"
Erdemir uses Cognex and ISRA; Isdemir has a custom AI system. Can these be unified under a single AI platform without replacing the camera hardware? What would the data architecture look like?

!!! question "Discussion 2: From Detection to Prevention"
Detecting defects after they occur captures value through sorting and downgrading. But the bigger prize is preventing defects by linking them to upstream process parameters. What data linkages exist today between quality inspection systems and L1/L2 process data?

!!! question "Discussion 3: Microstructure AI"
Erdemir R&D is using AI for microstructure characterisation. Could this capability be extended to production — e.g., inline microstructure prediction from process parameters — to guarantee mechanical properties without waiting for lab results?
