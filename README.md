# Temisola T. Solagbade — Data Analytics Portfolio

Welcome to my data analytics portfolio. Below are three end-to-end case studies demonstrating **data wrangling, exploratory data analysis (EDA), statistical testing, data visualization, and executive business recommendations** using **Python (Pandas, NumPy, Matplotlib, Seaborn)** and **Google Colab**.

---

## Featured Projects

| # | Project | Domain & Focus | Dataset Scope | Core Tools | Deliverables |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **[Cyclistic Bike-Share Behavioral Analysis](01-cyclistic-bike-share-analysis/)** | Mobility & Subscription Growth | `791,956` raw trips (`788,189` cleaned Q1 trips) | Python, Pandas, Matplotlib, Seaborn | [Notebook](01-cyclistic-bike-share-analysis/cyclistic_bike_share_analysis.ipynb) · [Report](01-cyclistic-bike-share-analysis/Cyclistic_Bike_Share_Case_Study_Report.docx) · [Slides](01-cyclistic-bike-share-analysis/Cyclistic_Bike_Share_Presentation.pdf) |
| **02** | **[Bellabeat Smart Wellness Product Analysis](02-bellabeat-wellness-case-study/)** | Consumer Health & Marketing Strategy | `940` activity days (`33` users) & `410` sleep logs (`24` users) | Python, Pandas, Matplotlib, Seaborn | [Notebook](02-bellabeat-wellness-case-study/bellabeat_wellness_analysis.ipynb) · [Report](02-bellabeat-wellness-case-study/Bellabeat_Wellness_Case_Study_Report.docx) · [Slides](02-bellabeat-wellness-case-study/Bellabeat_Wellness_Presentation.pdf) |
| **03** | **[Medical Insurance Charges & Risk Analysis](03-insurance-charges-risk-analysis/)** | Healthcare Actuarial & Risk Pricing | `1,338` policyholder records (`1,337` deduplicated) | Python, Pandas, NumPy, Matplotlib, Seaborn | [Notebook](03-insurance-charges-risk-analysis/insurance_charges_analysis.ipynb) · [Slides](03-insurance-charges-risk-analysis/Insurance_Charges_Presentation.pdf) |

---

## Project Highlights

### 01. [Cyclistic Bike-Share Behavioral Analysis](01-cyclistic-bike-share-analysis/)
* **Business Task:** Identify how annual members and casual riders use Cyclistic bikes differently to guide membership-conversion marketing campaigns.
* **Key Findings:**
  * **Volume vs. Duration:** Annual members generate **91.4%** of Q1 volume (`720,312` rides; `8.47 min` median duration), whereas casual riders take **2.7× longer** typical trips (`23.22 min` median; `89.55 min` mean).
  * **Commute vs. Leisure Split:** Members spike sharply at **8:00 AM and 5:00 PM** on weekdays around downtown transit hubs (*Canal St & Adams St*, *Clinton St*), while **47.3%** of casual rides occur on **Saturday and Sunday** afternoons around lakefront destinations (*Streeter Dr & Grand Ave*, *Lake Shore Dr*).
* **Recommendations:** Launch a tiered *Weekend & Leisure* annual pass, run geofenced dock-side campaigns at top waterfront hubs, and introduce a March *Spring Commuter Trial*.

---

### 02. [Bellabeat Smart Wellness Product Analysis](02-bellabeat-wellness-case-study/)
* **Business Task:** Analyze smart device activity and sleep habits to inform digital marketing and product positioning for the **Bellabeat Leaf** tracker and **Bellabeat App**.
* **Key Findings:**
  * **Step Deficit & Sedentary Impact:** **78.8%** of users (`26/33`) average below the CDC 10,000-step benchmark (`7,638` mean steps/day), and high sedentary time (`~16.5 hrs/day`) correlates strongly with reduced sleep duration (**$r = -0.601$**).
  * **Overnight Wearable Friction:** **27.3%** of active users (`9/33`) skipped sleep logging altogether, while logged nights averaged `6.99 hrs` asleep with `~39.3 mins` awake in bed.
* **Recommendations:** Position the screen-free **Bellabeat Leaf** (clip/necklace/bracelet) as a 24/7 comfort-first sleep tracker, launch in-app *"Move-to-Sleep Better"* sedentary alerts, and align ad spend with Saturday activity peaks and Sunday sleep recovery cycles.

---

### 03. [Medical Insurance Charges & Risk Driver Analysis](03-insurance-charges-risk-analysis/)
* **Business Task:** Quantify demographic and health factors driving billed medical charges (`$1,121.87` – `$63,770.43`) to support risk-based underwriting and preventive wellness programs.
* **Key Findings:**
  * **Primary Cost Multiplier:** Smokers (`20.5%` of policyholders) average **`$32,050`** (`$34,456` median)—nearly **3.8× higher** than non-smokers (`$8,441` average), confirmed by non-overlapping 95% confidence notches.
  * **Compounding Obesity Risk:** Clinical obesity (`BMI >= 30`, `52.8%` of cohort) adds `+$4,585` over overweight tiers and compounds with smoking into **`$35,000–$63,770`** high-severity claims, while age acts as the strongest continuous linear driver (**$r = 0.30$**).
* **Recommendations:** Implement two-dimensional `smoker × BMI` underwriting tiers, fund smoking cessation and weight-management rebates (prioritizing the Southeast region), and enroll middle-aged (`36–55`) policyholders in preventive metabolic screening.

---

## Technical Skills
* **Languages & Libraries:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), SQL, MATLAB
* **Analytics Workflow:** Data Cleaning & Deduplication, Schema Harmonization, Feature Engineering, Exploratory Data Analysis (EDA), Statistical Correlation & Hypothesis Testing, Executive Storytelling
