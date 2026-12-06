# Medical Insurance Charges & Risk Driver Analysis
**Author:** Temisola T. Solagbade | **Role:** Junior Data Analyst | **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Google Colab

## 1. Business Context & Objectives
Analyzing policyholder demographic, health, and medical billing records (`insurance.csv`) to identify which factors drive billed insurance charges (`$1,121.87` – `$63,770.43`) most strongly, supporting risk-tiered policy pricing and targeted wellness programs.

## 2. Data Cleaning & Feature Engineering (`n = 1,337`)
* **Audit & Deduplication:** Verified `0` missing values across all `7` columns (`age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`) in the initial `1,338` rows; identified `1` exact duplicate record (indices `195` and `581`) and removed it (`1,337` unique records).
* **Data Types & Engineered Tiers:** Converted `sex`, `smoker`, and `region` to `category` dtype; engineered `bmi_category` using WHO clinical cutoffs (`Underweight <18.5`, `Normal 18.5–24.9`, `Overweight 25.0–29.9`, `Obese >=30.0`) and `age group` (`Young 18–35`, `Middle-aged 36–55`, `Senior 56+`).

## 3. Summary of Analysis & Key Findings
| Factor / Segment | Key Metric | Analytical Takeaway |
| :--- | :--- | :--- |
| **Portfolio Charges (`n = 1,337`)** | Mean: `$13,279.12` \| Min: `$1,121.87` \| Max: `$63,770.43` | Right-skewed distribution with a high-cost claim tail up to `$63,770.43` |
| **Smoking Status** | Smokers (`274`, `20.5%`): `~$32,050` mean (`~$34,456` median) vs. Non-Smokers (`1,063`, `79.5%`): `~$8,441` mean | **Primary cost driver (~`3.8×` multiplier)**; non-overlapping 95% confidence notches |
| **BMI & Obesity (`BMI >= 30`)** | Obese (`706`, `52.8%`): `$15,572.04` \| Overweight (`386`): `$10,987.51` \| Normal (`225`): `$10,409.34` | Sharp `+$4,584.53` jump at obesity threshold; compounds with smoking into `$35k–$63.8k` claims |
| **Age Group** | Young (`573`): `$9,758.62` \| Middle-aged (`548`): `$14,785.69` \| Senior (`216`): `$18,795.99` | Strongest continuous linear correlate ($r = 0.30$); seniors average nearly `2×` young adults |
| **Region & Dependents** | Southeast: `$14,735.41` \| Northeast: `$13,406.38` \| Northwest: `$12,450.84` \| Southwest: `$12,346.94` | Secondary effects; dependents show weak correlation ($r = 0.07$), peaking at 2 children (`$15,073.56`) |

## 4. Visualizations
![Average Medical Insurance Charges by Region](images/insurance_chart_0.png)
![Average Medical Insurance Charges by Age](images/insurance_chart_1.png)
![Proportion of Smokers vs. Non-Smokers](images/insurance_chart_2.png)
![Distribution of Medical Insurance Charges](images/insurance_chart_3.png)
![Insurance Charges: Non-Smoker vs. Smoker](images/insurance_chart_4.png)
![BMI vs. Medical Insurance Charges by Smoking Status](images/insurance_chart_5.png)
![Correlation Heatmap: Charges, Age, BMI & Children](images/insurance_chart_6.png)

## 5. Strategic Recommendations
1. **Adopt Compound Risk Tiering in Underwriting:** Replace flat smoker surcharges with a two-dimensional pricing matrix combining smoking status and clinical obesity (`BMI >= 30`) to reflect extreme `$35k–$63.8k` compound claim risk.
2. **Launch Targeted Cessation & Weight-Management Incentives:** Offer premium rebates, nicotine-replacement support, and nutrition/telehealth coaching for smokers (`20.5%`) and obese members (`52.8%`), prioritizing the Southeast region (`$14,735` average charge).
3. **Introduce Age-Indexed Preventive Care & Interaction Modeling:** Enroll Middle-aged (`36–55`) policyholders in preventive metabolic and cardiovascular care ahead of the Senior (`$18,796`) tier, and include a `smoker × BMI` interaction term in predictive pricing models.

## Deliverables in This Folder
* [Colab Notebook](insurance_charges_analysis.ipynb)
* [Presentation Deck](Insurance_Charges_Presentation.pdf)
```[cite: 12, 13]

