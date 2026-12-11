
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
This report examines the environmental impact of google, a major data-centre operator, and Netflix, a global digital streaming platform. It focuses on electricity consumption, carbon emissions, water usage amd opportunities to reduce environmental impact. Google reported that its data centre electricity consumption reached approximately 41.2 million MWh in 2025. although it matched 100% of its global electricity consumption with renewable electricity, its location-based emmisions remained significantly higher than its market-based emmisions.
 Google also reported increasing water consumption, highlighting the importance of responsible cooling systems.
Netflix reported approximately 1.09 million metric tonnes of CO₂e in market-based emissions in 2025, with most emissions coming from its wider business activities rather than streaming alone. 
The most impactful improvement for Google would be increasing access to clean electricity in individual regions. For Netflix, it would be improving the efficiency of its digital services and reducing emissions from its productions and suppliers.
<img width="1291" height="719" alt="image" src="https://github.com/user-attachments/assets/7cdac089-1f51-4ea6-8808-09b98fc72609" />

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
According to Google's 2026 Environmental Report, which covers 2025, the company reports the following environmental results:
Scope 1 emissions: 86,100 metric tonnes of CO₂e in 2025, mainly from fuel consumption, backup generators and refrigerant leakage.
Scope 2 emissions (location-based): 15,148,700 metric tonnes of CO₂e in 2025, reflecting the electricity grids supplying its operations.
Scope 2 emissions (market-based): 2,815,000 metric tonnes of CO₂e in 2025, taking account of Google's clean-energy purchasing arrangements. 
Scope 3 emissions: Approximately 11.6 million metric tonnes of CO₂e under Google's ambition-based reporting methodology, mainly associated with its supply chain, hardware manufacturing and data-centre construction. 
Electricity consumption: Google's data centres consumed approximately 42.4 million MWh of electricity in 2025. 
Renewable electricity: Google matched 100% of its global electricity consumption with renewable electricity in 2025. However, this does not mean every data centre operated entirely on renewable electricity at every hour. 
Power Usage Effectiveness (PUE): Google reported an average fleet-wide PUE of 1.09 in 2025, showing relatively efficient use of energy for its data-centre infrastructure. 
Water consumption: Google's data centres consumed approximately 10,523 million US gallons of water in 2025. 
Water replenishment: Google replenished approximately 7.7 billion gallons of water in 2025, equivalent to 78% of its total freshwater consumption. 
Google also signed agreements for more than 12 GW of additional clean energy in 2025 to support its growing electricity demand. 
<img width="1147" height="860" alt="image" src="https://github.com/user-attachments/assets/42b446ca-6844-409e-994a-f94897c432d9" />

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

Location-based (LB) emissions calculate electricity emissions using the average carbon intensity of the local electricity grid. Market-based (MB) emissions take into account contractual electricity purchases, such as renewable energy certificates and clean-energy agreements.
LB is important for engineering decisions because it shows the emissions associated with the actual electricity grid supplying a data centre. Engineers can use this information to choose lower-carbon regions and schedule flexible computing activities when electricity is cleaner.
Google Cloud provides a Carbon Footprint tool that shows both LB and MB emissions. It allows customers to examine emissions by project, product, region and month, helping organisations understand and reduce their cloud-related carbon footprint. 
<img width="886" height="675" alt="image" src="https://github.com/user-attachments/assets/c869d3ce-2d2f-43d6-9945-ebb52d0fbb04" />

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

Google must balance electricity availability, carbon emissions, water consumption and network performance when choosing data-centre locations. Locating data centres in regions with cleaner electricity can reduce carbon emissions, but these locations may be further away from customers, increasing latency and network costs.
Water is another important consideration. Evaporative cooling can reduce electricity consumption but uses water through evaporation. Air-based cooling generally reduces direct water consumption but may require additional electricity, particularly in hot weather. The International Energy Agency identifies water consumption and electricity demand as important challenges for expanding data-centre infrastructure. 
Google's 2026 Environmental Report also highlights the importance of considering local water availability when choosing cooling systems. In 2025, 13% of Google's freshwater withdrawals came from areas experiencing high water depletion or scarcity risk. Therefore, Google should consider local water conditions, seasonal demand and electricity carbon intensity before expanding data centres.
<img width="1292" height="860" alt="image" src="https://github.com/user-attachments/assets/0344321b-1186-44b3-97dd-95d72102b444" />


## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

Netflix publishes an annual Environmental, Social and Governance (ESG) Report explaining its carbon emissions, environmental targets and sustainability initiatives.
Its 2025 report provides the following figures:
Scope 1 emissions: 38,379 metric tonnes of CO₂e in 2025, mainly from direct fuel consumption.
Scope 2 emissions (market-based): 160 metric tonnes of CO₂e in 2025. 
Scope 2 emissions (location-based): 41,284 metric tonnes of CO₂e in 2025. 
Scope 3 emissions: 1,053,697 metric tonnes of CO₂e in 2025, mainly associated with indirect business activities and its supply chain.
Total market-based emissions: Approximately 1,092,236 metric tonnes of CO₂e in 2025. 
Renewable electricity: 
Climate target: Netflix aims to reduce its emissions by approximately half by 2030 and support global net-zero goals by addressing remaining emissions. 
Netflix also reports that its streaming infrastructure represents a relatively small proportion of its overall carbon footprint. Corporate activities and film and television production are more significant sources of emissions. 
<img width="1529" height="860" alt="image" src="https://github.com/user-attachments/assets/66e64c53-2888-4338-8d8d-c3dfac307c2d" />

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

Netflix mainly operates as a video-streaming platform, delivereing films and television programmes to millions of viewers. Its services depend on data storage, cloud computing, video encoding and content delivery networks.
One practical opportunity is to schedule non-urgent computing activities, such as vibe encoding, software testing anmd background data analysis, during periods when electricity grids have lower carbon intensity. Netflix uses its Open Connect content delivery network to store content closer to viewers. This reduces the distance data must travel and supports efficient content delivery. Improving video encoding and bitrate efficiency also reduce unnecessary data transmission while maintaining good picture quality.
These improvements could help reduce energy consumoption without negatively affecting the viewing experience.
<img width="1464" height="860" alt="image" src="https://github.com/user-attachments/assets/c57b33d3-7da0-414f-b85a-69acb1431e92" />

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*


Netflix does not publish a separate global Water Usage Effectiveness(WUE) figure for its streaming infrastructure in its 2025 ESG Report. Its digital services depend on data centres and content delivery infrastructures, including third-party providers.
Data centre- cooling can require significant amounts of water, particularly in hot and water-stressed regions. Evaporative cooling can reduce electricity consumption but increase direct water consumption.
Netflix should work with its infrastructure providers to understand the water footprint associated with its digital services. It should also encourage more detailed reporting of regional water consumption, WUE and peak-day water demand. This would improve transparency and help identify environmental risks.
<img width="700" height="409" alt="image" src="https://github.com/user-attachments/assets/2ebc2e78-1182-4e90-b1ff-b8062dd00470" />

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*
- Recommendation for google 
Google should increase the availability of clean electricity in regions where its data centres operate. It should also expand regional reporting of location-based emissions and water consumption, including peak-day demand. These improvements would help engineers choose cleaner locations, schedule computing workloads more efficiently and reduce pressure on local water resources.
.<img width="1289" height="860" alt="image" src="https://github.com/user-attachments/assets/c5ca4f48-1d1c-4bb3-8f0a-e6935ea95911" />

- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---Recommendation for Netflix
Netflix should introduce more carbon-aware scheduling for non-urgent computing activities, including video encoding, testing and background data analysis. These activities should be moved towards periods and regions with lower location-based electricity emissions, provided that streaming quality and performance are maintained. Netflix should also publish more detailed information about the water impact of its third-party data-centre infrastructure
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/0134c86b-2ea1-4473-a1cd-4021aa83d2db" />

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

 1. Google (2026). 2026 Environmental Report – Greenhouse Gas Emissions and Environmental Metrics.
Google 2026 Environmental Report
2. Google (2026). 2026 Environmental Report – Energy for Our Data Centres and Clean Energy.
Google Sustainability Report and Highlights
3. Google (2026). 2026 Environmental Report – Water Use and Replenishment.
Google Environmental Report – Water Data
4. Netflix (2026). 2025 Environmental, Social and Governance Report.
Netflix 2025 ESG Report
5. Google Cloud (2026). Carbon Footprint.
Google Cloud Carbon Footprint
6. International Energy Agency (2025). Energy and Water Considerations for Data Centres.

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*
LB (Location-based): Emissions calculated using the average carbon intensity of the local electricity grid.
MB (Market-based): Emissions calculated using electricity purchasing agreements and energy certificates.
WUE (Water Usage Effectiveness): Water consumed by a data centre relative to its IT electricity consumption.
PUE (Power Usage Effectiveness): Total data-centre energy divided by the energy used by IT equipment.
Scope 1: Direct emissions from sources owned or controlled by a company.
Scope 2: Indirect emissions from purchased electricity, heating and cooling.
Scope 3: Other indirect emissions from supply chains and business activities
---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
