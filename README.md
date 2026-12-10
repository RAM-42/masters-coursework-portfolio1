# MSc Project Management, Finance and Risk — Coursework & Dissertation Portfolio

This repository contains selected dissertations, coursework reports, statistical modeling assignments, business plans, and interactive data visualizations completed during my **MSc in Project Management, Finance and Risk** at **City St George's, University of London**.

---

## Contents

### 1. MSc Dissertation (EPM930)
* **File:** [`250055267_ReidMorrice_EPM930_Dissertation.pdf`](250055267_ReidMorrice_EPM930_Dissertation.pdf)
* **Title:** *A Generic Model of Oil Supply Chain Resilience Under Chokepoint Closure, Validated on the 2026 Strait of Hormuz*
* **Description:** Developed a generic, daily node-and-flow simulation model in Python to evaluate physical supply chain resilience and financial exposure for import-dependent economies during maritime chokepoint disruptions. Fitted closure durations to a three-point PERT distribution across 13 historical disruptions and executed 10,000 Monte Carlo iterations across seven closure severities for Japan and South Korea. Quantified resilience via a five-stage survival ladder, Time to Survival (TTS), Time to Recovery (TTR), and first-year excess import cost (95% and 99% VaR and CVaR). Validated out-of-sample against empirical market data from the 2026 Strait of Hormuz closure.
* **Tools & Methods:** Python, Monte Carlo Simulation, PERT Distribution Fitting, Node-and-Flow Network Modeling, Value at Risk (VaR) & Conditional VaR (CVaR), Out-of-Sample Empirical Validation.

### 2. Risk Analysis and Management (EPM943)
* **File:** [`250055267_ReidMorrice_EPM943_Coursework.pdf`](250055267_ReidMorrice_EPM943_Coursework.pdf)
* **Title:** *Monte Carlo NPV Simulation & Investment Risk Analysis*
* **Description:** Built a 100,000-iteration Monte Carlo simulation in Python to evaluate the capital investment viability of a 10-year mining machinery project under stochastic operating costs (truncated normal distribution) and probabilistic annual price movements. Generated Net Present Value (NPV) histograms and Cumulative Distribution Functions (CDFs), evaluated downside tail risk via percentiles and standard deviation, and conducted discount-rate sensitivity experiments (5%, 15%, and 41% break-even threshold) to inform capital allocation decisions.
* **Tools & Methods:** Python (`NumPy`, `Matplotlib`), Monte Carlo Simulation, Net Present Value (NPV) Modeling, Sensitivity Analysis, Probabilistic Risk Assessment.

### 3. Financial Engineering & Planning (EPM947) *(co-authored with Nikolas Michael, Group 11)*
* **Files:** [`Group11_NikoReid_EPM947_ReportCW.pdf`](Group11_NikoReid_EPM947_ReportCW.pdf) & [`Group11_NikoReid_EPM947_SupplementryCW.xlsx`](Group11_NikoReid_EPM947_SupplementryCW.xlsx)
* **Title:** *EPM947 Financial Engineering & Planning Coursework Report 2026*
* **Description:** Completed a three-part quantitative financial engineering coursework covering credit derivatives, stochastic processes, and binomial option pricing/strategies:
  * **Credit Default Swap (CDS) Valuation:** Modeled a 39-month quarterly-pay CDS (£37,000 notional, 2.17% annual spread, default intensity λ = 0.0274, short rate r = 2.16%), calculating survival/default probabilities, a premium leg of £2,397.51, a zero-recovery protection leg of £3,037.66, and net buyer/seller values of +£640.15 / −£640.15.
  * **Stochastic Calculus, Volatility & Monte Carlo Paths:** Derived Arithmetic and Geometric Brownian Motion SDEs via Itô's lemma, estimated 35 monthly log-returns on Microsoft (MSFT, Apr 2023–Mar 2026; annualized historical volatility 21.36%), solved for Black-Scholes implied volatility (36.34%) via Goal Seek on a June 2026 ATM call (S₀ = $428.07, K = $425), and simulated 100-step Monte Carlo paths for both models.
  * **Binomial Option Trees & Payoff Strategies:** Built 5-step and 15-step Cox-Ross-Rubinstein binomial trees (European and American calls/puts across strikes K₁ = $420, K₂ = $425, K₃ = $430 for 20 Nov 2026 expiry), examined early-exercise premia and put-call parity, compared model premiums against market prices, and analyzed six payoff/profit profiles (Covered Call, Protective Put, Bull Call Spread, Bear Put Spread, Strip, and Butterfly Spread).
* **Tools & Methods:** Excel (Goal Seek, Binomial Trees, Payoff/Profit Modeling), Itô's Lemma, Black-Scholes Implied Volatility, Credit Default Swap Pricing, Monte Carlo Path Simulation.

### 4. Digital Innovation and Entrepreneurship (EPM810)
* **File:** [`250055267_ReidMorrice_EPM810_BusinessPlan.pdf`](250055267_ReidMorrice_EPM810_BusinessPlan.pdf)
* **Title:** *EPM810 Digital Innovation and Entrepreneurship Business Plan Coursework - 2025/2026 (Team 1)*
* **Description:** Authored a comprehensive business plan for **PIP (Price Intelligence Platform)**, a UK multi-retailer e-commerce marketplace featuring **PIPET** (proprietary order-splitting, real-time inventory mirroring, and unified tracking technology) that enables single-basket multi-store checkout without white-label competition against independent retailers. Covers market sizing (TAM £145B, SAM £40B, SOM £796M), UK regulatory/dynamic-pricing tailwinds (including the DMCC Act 2024), competitive positioning, GTM and retention ("PIP Points"), a 5-year roadmap, two-round £2M funding plan (£500k + £1.5M for 20% equity), Year 1–3 GMV/revenue projections (£3M GMV / ~£315k revenue in Year 1 rising to £20M GMV / ~£1.7M revenue and profitability by Year 3), break-even analysis, and SWOT/risk mitigation.
* **Tools & Methods:** Market Sizing (TAM/SAM/SOM), Unit Economics & Break-Even Modeling, Cash Flow & Funding Planning, Competitive & SWOT Analysis, Go-to-Market Strategy.

### 5. Data Visualisation and Analysis (EPM899)
* **Files:** [`250055267_ReidMorrice_EPM899_Coursework2.pdf`](250055267_ReidMorrice_EPM899_Coursework2.pdf) & Tableau Workbook (`*.twb`)
* **Title:** *The Global Energy Transition: Decoupling, Decarbonization, Demographics, and Substitution*
* **Description:** Designed an interactive four-chart Tableau dashboard and accompanying research report examining global energy transitions from 1970 to 2024. Segmented countries into four *Energy-Economic Profiles* (Decoupled, Developing, Industrializing, Energy Intense) using custom calculated fields and power-trend regression ($R^2 = 0.464$). Evaluated electricity carbon intensity vs. low-carbon generation share via small-multiples dual-axis charts, mapped population growth against fossil fuel demand using dual-layer geographic maps, and analyzed fuel substitution vs. addition using stacked area charts.
* **Tools & Methods:** Tableau Desktop (Calculated Fields, Parameters, Dual-Axis & Dual-Layer Maps, Trend Modeling), Longitudinal Data Analysis, Statistical Outlier Filtering.

### 6. Mathematics Fundamentals with Python Programming (EPM907)
* **File:** [`250055267_ReidMorrice_EPM907_PythonAssignment.pdf`](250055267_ReidMorrice_EPM907_PythonAssignment.pdf)
* **Title:** *Introduction to Data Analysis & Probability Distributions*
* **Description:** Performed exploratory data analysis (EDA) and statistical profiling on a 1,062-row multi-state retail coffee chain dataset in Google Colab. Computed descriptive statistics, binned frequency distributions, empirical product probability distributions, and compared discrete empirical sales histograms against continuous theoretical Probability Density Functions (PDFs).
* **Tools & Methods:** Python (`pandas`, `NumPy`, `SciPy`, `Matplotlib`), Google Colab, Exploratory Data Analysis (EDA), Probability Density Functions (PDF).

### 7. Additional Coursework *(Files not included in this repository)*
* **Supply Chain Management:** Coursework and analytical work covering supply chain operations, flow/inventory dynamics, and resilience.
* **Project Lifecycle (Microsoft Project):** Coursework and scheduling plans developed in Microsoft Project across project lifecycle stages.
* **Management of Projects:** Coursework addressing project governance, planning, execution, and risk/delivery management.

---

## Skills Demonstrated

* **Quantitative Risk & Financial Modeling:** Monte Carlo simulation, Value at Risk (VaR / CVaR), Net Present Value (NPV) under uncertainty, PERT probability distributions, CDS valuation, binomial option trees, and one-at-a-time sensitivity analysis.
* **Project Management & Supply Chain:** End-to-end project lifecycle planning, Microsoft Project scheduling, project governance/management, and supply chain resilience & operations analysis.
* **Commercial Strategy, Unit Economics & Venture Planning:** TAM/SAM/SOM market sizing, break-even and cash-flow modeling, funding round structuring, go-to-market strategy, and risk/SWOT assessment.
* **Programming & Data Science:** Python (`NumPy`, `pandas`, `SciPy`, `Matplotlib`), rule-based daily supply chain simulation, and reproducible data pipelines.
* **Business Intelligence & Visualization:** Tableau dashboard engineering, custom calculated fields, dynamic parameters, spatial mapping, and executive visual storytelling.
* **Academic & Empirical Research:** Out-of-sample model validation against empirical macroeconomic/energy datasets (IEA, EIA, JODI, METI, PETRONET) and structured technical writing.

---

## About Me

**Reid Morrice**  
MSc in Project Management, Finance and Risk — City St George's, University of London  

I am interested in quantitative risk analysis, supply chain resilience, project management, energy markets, commercial strategy, and data-driven decision-making. Feel free to connect or reach out regarding opportunities in risk management, project delivery, analytics, strategy, or project finance.

* **LinkedIn:** [https://www.linkedin.com/in/reid-morrice](https://www.linkedin.com/in/reid-morrice)

---

## Sharing and Confidentiality

Materials in this repository are shared for portfolio and educational demonstration purposes in accordance with institutional academic guidelines. Please do not copy, redistribute, or submit any portion of this work as your own.
