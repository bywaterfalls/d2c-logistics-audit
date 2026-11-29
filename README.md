# D2C Logistics & Customer Satisfaction Data Audit

This repository contains the complete analytical pipeline (`d2c_logistics_audit.ipynb`) used to diagnose elevated logistics costs, escalating 1-star reviews, and payment dispute risks for a D2C e-commerce brand. By auditing a 99,441-order dataset across 9 relational tables, this project identifies critical operational bottlenecks and provides data-driven remediation strategies.

## 📌 Executive Summary

* **The Problem:** The brand is experiencing a margin drain from high freight costs, coupled with a surge in customer dissatisfaction and chargeback risks.
* **The Investigation:** Triangulating order statuses, shipping SLAs, product weights, and NLP-driven customer review analysis to isolate the root causes of margin bleed.
* **The Verdict:** The fulfillment network is heavily bottlenecked by heavy-item (`>=10kg`) shipments to specific regional states (North/Northeast), leading to exponential spikes in SLA breaches, 1-star reviews, and credit card disputes.

---

## 📊 Key Findings & Business Impact

### 1. High Logistics Cost Bleeding
Delivered orders generated R$ 13.22M GMV against R$ 2.20M in freight costs (16.6% of GMV). Crucially, 3.19% of orders (3,075 shipments) cost more to ship than the item's retail price. The North/Northeast regions absorb the worst of this cost drag, with states like Maranhão (MA) hitting a 26.3% freight-to-GMV ratio. Heavy shipments (`>20kg`) average R$ 105.39 in freight, 6.2x higher than standard `<=1kg` orders.

![Freight Cost by State and Weight Band](Plots%20and%20Charts/freight_analysis.png)

### 2. The ~40% Heavy-Item Regional Bottleneck
While the national late delivery rate sits at 8.11%, regional bottlenecks are severe. Maranhão (MA) carries a 19.67% baseline late rate, which escalates disastrously as order weight increases:
* `>=15kg:` 41.7% late delivery rate (50.0% 1-star reviews)
* `>=20kg:` 44.4% late delivery rate (44.4% 1-star reviews)
* Rio de Janeiro (RJ) represents the highest-volume heavy bottleneck, with `>=10kg` orders spiking to a 39.1% late delivery rate and 41.3% 1-star review rate during peak months.

![Late Delivery Rate by State and Minimum Weight](Plots%20and%20Charts/late_delivery_escalation.png)

### 3. Causal Link: Late Deliveries Spike 1-Star Reviews & Disputes
Missing delivery SLAs directly damages customer retention and payment security. Late deliveries drive a 6.9x spike in 1-star reviews (jumping from 6.59% to 45.27%) and a 2.9x spike in refund/dispute mentions in text reviews. For heavy orders (`>=10kg`) that arrive late, the brand faces a 48.32% 1-star review rate and a 38.43% credit-card chargeback exposure risk.

![1-Star Review and Dispute Keyword Rates by Order Segment](Plots%20and%20Charts/review_dispute_segments.png)

---

## 🛠 Actionable Recommendations

* **Regionalize Heavy Inventory:** Split heavy SKUs (`>=10kg`) away from a single-hub dispatch model. Shift to Northeast regional fulfillment or contract dedicated LTL freight carriers for MA, AL, SE, and CE, alongside dedicated capacity for the high-volume RJ market.
* **Fix Carrier Handoff SLAs & Promised Windows:** Carrier handoff delays jump from 8.2% on light items to 17.6% on heavy items, driving heavy-item late delivery risks from 7.2% to 26.2%. Enforce strict 24-hour pickup SLAs for heavy items and proactively pad Northeast transit estimates to manage customer expectations.
* **Pre-Emptive Chargeback Mitigation:** Deploy automated proactive outreach or partial freight-credit offers the moment a heavy credit-card order breaches its carrier handoff SLA, neutralizing the escalation to 1-star reviews and chargebacks.

---

## 💻 Technical Implementation

* **Environment:** Fully containerized using Docker with dependencies managed via `requirements.txt`.
* **Data Ingestion:** Processing 99,441 orders, 112,650 items, and 99,224 customer reviews using `pandas` and `numpy`.
* **Feature Engineering:**
  * Created boolean flags for SLA breaches (`is_late`, `carrier_late`) by comparing estimated, carrier-handoff, and customer-delivery timestamps.
  * Engineered weight bands (`weight_band`) to isolate heavy freight performance.
* **NLP & Risk Triangulation:** Since the schema lacks a native chargeback flag, risk was modeled using Regex pattern matching on customer reviews (e.g., `estorno`, `reembolso`, `contest`, `dinheiro de volta`) and combined with payment type (`credit_card`) and low review scores to calculate dispute exposure.
* **Statistical Validation:** Deployed `scipy.stats.chi2_contingency` and Fisher's exact tests to prove the statistical significance (p < 0.05) between SLA breaches, 1-star reviews, and dispute mentions.

---

## 👨‍💻 About the Author
**Madhav Pani, Founder and CEO of Waterfalls**
