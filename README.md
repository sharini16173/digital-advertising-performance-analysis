# 📊 Meta Ad Performance Analytics (Power BI)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📂 Repository Structure

    Meta-Ad-Performance-Analytics/
    ├── Meta_Ad_Performance_Dashboard.pbix   # Interactive Power BI report file
    ├── data/
    │   └── meta_ads_dataset.csv             # Cleaned campaign performance dataset
    ├── images/
    │   ├── facebook_dashboard.png           # Facebook executive view screenshot
    │   └── instagram_dashboard.png          # Instagram executive view screenshot
    └── README.md                            # Complete project documentation

---

## 📌 Executive Summary
This end-to-end Business Intelligence project analyzes **$4.20M in multi-channel advertising spend** across **Facebook** and **Instagram**, covering **340K impressions**, **40K clicks**, **46K engagements**, and **~1.7K purchases**. Built in **Power BI**, the dashboard transforms raw ad-campaign logs into an interactive decision-making tool that helps marketing teams evaluate channel ROI, compare creative formats, isolate high-intent audience segments, and optimize ad scheduling.

---

## 🎯 Business Problem & Objectives
Marketing teams running parallel campaigns across Facebook and Instagram often rely on top-of-funnel vanity metrics (impressions and clicks) rather than bottom-funnel conversion efficiency. Without a unified view of ad formats, demographics, and time-of-day trends, ad budgets are frequently wasted on low-converting creatives and off-peak hours.

### Key Business Questions Solved
1. **Channel Efficiency:** Between Facebook and Instagram, which platform generates stronger conversion and purchase rates per dollar spent?
2. **Creative Performance:** Which ad formats (Carousel, Stories, Image, Video) drive actual purchases versus passive clicks?
3. **Audience Targeting:** Which age brackets, gender segments, and geographic regions yield the highest engagement and click volume?
4. **Dayparting & Scheduling:** Which hours of the day and weeks of the year exhibit peak user activity for bid optimization?

---

## 🛠️ End-to-End Technical Contributions

### 1. Data Preparation & Transformation (Power Query)
- Cleaned and standardized multi-platform campaign records, resolving inconsistent data types, nulls, and formatting issues.
- Engineered time-intelligence fields (**Hour**, **Day**, **Week Number**, **Month**) to support hourly trend lines, weekly stacked bar charts, and interactive calendar heatmaps.
- Structured campaign dimensions (`Platform`, `Campaign Name`, `Ad Type`, `Target Interest`, `Gender`, `Age`, `Country`) for fast, responsive cross-filtering.

### 2. Core Funnel KPI Engineering (DAX)
Built explicit, reusable DAX measures to guarantee accurate aggregation across every slicer and visual context:

    CTR = DIVIDE([Total Clicks], [Total Impressions], 0)
    Engagement Rate = DIVIDE([Total Engagements], [Total Impressions], 0)
    Conversion Rate = DIVIDE([Total Purchases], [Total Clicks], 0)
    Purchase Rate = DIVIDE([Total Purchases], [Total Impressions], 0)
    Avg Budget per Campaign = DIVIDE([Total Budget], DISTINCTCOUNT(Campaigns[Campaign_ID]), 0)

### 3. Dynamic Measure Switcher (UX & Architecture)
To avoid bloating the report with duplicate pages for each metric, I built a disconnected selector table paired with `SWITCH()` and `SELECTEDVALUE()`:

    Dynamic Measure =
    SWITCH(
        SELECTEDVALUE('Metric Selector'[Metric]),
        "Clicks", [Total Clicks],
        "Engagements", [Total Engagements],
        "Impressions", [Total Impressions],
        "Purchases", [Total Purchases],
        [Total Clicks]
    )

*Contribution Impact:* Enables stakeholders to dynamically switch every demographic, geographic, and time-series visual between **Clicks** and **Engagements** in a single click while maintaining a clean, compact single-page layout.

### 4. Dashboard Design & Interactive Features
- **Executive KPI Ribbon:** 12 structured KPI cards separating volume metrics (Impressions, Clicks, Shares, Comments, Purchases, Engagements) from efficiency and spend metrics (CTR, ER, CR, PR, Total Budget, Avg. Budget/Campaign).
- **Platform Navigation Panel:** Dedicated Facebook and Instagram toggle buttons alongside dropdowns for `Select Dynamic Measure`, `Campaign Name`, and `Target Interest`.
- **Multi-Dimensional Visuals:** Gender donut chart, Age distribution bar chart, Bing geographic map, Weekly Ad-Type stacked bar chart, Hourly trend area chart, interactive Monthly Calendar heatmap, and a conditional-formatted Ad-Type performance matrix.

---

## 📈 Platform & Ad-Format Performance Benchmarks

### Facebook vs. Instagram Overview

| Metric | Facebook | Instagram | Analytical Takeaway |
| :--- | :---: | :---: | :--- |
| **Impressions** | 124K | 216K | Instagram delivered +74% higher reach |
| **Clicks** | 15K | 25K | Instagram generated +67% more clicks |
| **Engagements** | 17K | 29K | Instagram drove +71% more engagements |
| **Purchases** | 708 | 1K | Instagram led in total purchase volume |
| **CTR** | 11.86% | 11.76% | Comparable top-of-funnel click interest |
| **Engagement Rate (ER)** | 13.60% | 13.56% | Comparable audience interaction rate |
| **Conversion Rate (CR)** | 4.82% | **5.21%** | **Instagram (+39 bps stronger conversion)** |
| **Purchase Rate (PR)** | 0.57% | **0.61%** | **Instagram (+4 bps higher purchase yield)** |
| **Total Budget** | $2.01M | $2.19M | Similar overall capital allocation |
| **Avg. Budget / Campaign** | $50.19K | **$49.83K** | **Instagram (Slightly lower cost per campaign)** |

### Ad Format Efficiency by Platform

| Ad Type | FB Impressions | FB CTR | FB CR | IG Impressions | IG CTR | IG CR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Carousel** | 38.9K | 11.70% | **5.23%** | 47.8K | 11.73% | 5.05% |
| **Stories** | 37.4K | 11.70% | 5.00% | **71.5K** | 11.75% | **5.52%** |
| **Video** | 10.3K | 11.96% | 4.39% | 45.8K | **11.88%** | 5.22% |
| **Image** | 37.3K | **12.17%** | 4.35% | 50.9K | 11.67% | 4.91% |

---

## 🔍 Deep-Dive Analytical Findings

### 1. Platform Efficiency & Budget ROI
- While Facebook and Instagram performed almost identically at the top of the funnel (~11.8% CTR and ~13.6% ER), **Instagram outperformed Facebook in bottom-funnel conversions** (**5.21% CR** vs. **4.82% CR**) while maintaining a slightly lower average spend per campaign (**$49.83K** vs. **$50.19K**).

### 2. Creative Format Divergence
- **Instagram:** **Stories** dominated both scale and conversion efficiency, generating **71.5K impressions**, **8.4K clicks**, a **5.52% CR**, and a **0.65% PR**.
- **Facebook:** **Carousel** ads achieved the highest conversion rate (**5.23% CR**, **0.61% PR**). Conversely, **Image** ads drove the highest CTR (**12.17%**) and ER (**13.88%**) but the lowest conversion rate (**4.35%**), proving that high click volume does not automatically translate to purchases.

### 3. Audience Demographics
- Across both channels, clicks and engagements concentrated heavily among young adults aged **16–30**, tapering steadily after age 30.
- On Instagram, **Female** audiences accounted for **43%** of total engagements (compared to **22% Male**). On Facebook, clicks were evenly split between **Female (37%)** and **All/Unspecified (37%)** segments.

### 4. Geographic & Hourly Timing Patterns
- Geographic mapping highlighted primary demand hubs across **North America**, **Europe**, **Australia**, and **India**.
- Hourly trend analysis exposed consistent activity spikes during midday (**12:00 PM – 1:00 PM**) and evening browsing windows (**6:00 PM – 9:00 PM**), with noticeable drops during late-night hours.

---

## 💡 Strategic Business Recommendations

| Focus Area | Actionable Recommendation | Expected Business Impact |
| :--- | :--- | :--- |
| **Budget Reallocation** | Shift 15–20% of spend from lower-converting Facebook Image ads toward **Instagram Stories (5.52% CR)** and **Facebook Carousels (5.23% CR)**. | Increases purchase volume without increasing total ad spend. |
| **Audience Targeting** | Prioritize acquisition budgets on the **16–30 age cohort** and tailor Instagram creative messaging toward female-leaning segments. | Eliminates wasted impressions on lower-converting older demographics. |
| **Ad Scheduling (Dayparting)** | Apply bid multipliers during **12:00 PM – 1:00 PM** and **6:00 PM – 9:00 PM** peak windows; cap off-peak delivery. | Captures high-intent traffic and improves overall ROAS. |
| **Full-Funnel Retargeting** | Deploy Facebook Image ads strictly for top-of-funnel awareness (leveraging their 12.17% CTR), then retarget clickers with Carousel ads to close purchases. | Bridges the gap between high click interest and bottom-funnel conversion. |

---

## 🖼️ Screenshots

### Facebook Dashboard
<img width="1327" height="743" alt="image" src="https://github.com/user-attachments/assets/12c27b9f-0625-42b5-a8cf-d59e14d6d88e" />


### Instagram Dashboard
<img width="1327" height="742" alt="image" src="https://github.com/user-attachments/assets/dc5d8177-88ef-4ac0-8fe2-e1e989ac3291" />

---

## 🚀 How to Run This Project
1. Download `Meta_Ad_Performance_Dashboard.pbix` from this repository.
2. Open it in **Microsoft Power BI Desktop**.
3. Use the right-hand panel to toggle between **Facebook** and **Instagram**, or change metrics dynamically via the **Select Dynamic Measure** dropdown.

---

## 👤 Author
**Sharini G.**  
Aspiring Data Analyst | SQL • Python • Power BI • Tableau • Excel  
🔗 [GitHub Profile](https://github.com/sharini16173)
---

## 👤 Author

**Sharini G**

- 💼 LinkedIn: [linkedin.com/in/sharini-g-571546382](https://www.linkedin.com/in/sharini-g-571546382)
- 📧 Email: [g.sharini1601@gmail.com](mailto:g.sharini1601@gmail.com)
- 🐙 GitHub: [github.com/sharini16173](https://github.com/sharini16173)

⭐ If you found this project useful, consider giving it a star!
