# Bellabeat Wellness Case Study: How Can a Wellness Company Play It Smart?
**Author:** Temisola T. Solagbade | **Role:** Junior Data Analyst | **Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), Google Colab

## 1. Business Task & Stakeholders (Ask Phase)
Bellabeat manufactures health-focused smart products designed for women—including the **Bellabeat App**, **Leaf** wellness tracker, **Time** watch, **Spring** smart water bottle, and **Bellabeat Membership**. Cofounder and CCO **Urška Sršen**, cofounder **Sando Mur**, and the **Bellabeat Executive Team** tasked the analytics team with analyzing non-Bellabeat smart device usage data to uncover consumer activity and sleep trends and apply them to a selected product line to guide marketing strategy.

## 2. Data Sources & Limitations (Prepare Phase)
* **Datasets:** Public *FitBit Fitness Tracker Data* (CC0: Public Domain, Mobius on Kaggle), April 12 – May 12, 2016 export (`mturkfitbit_export_4.12.16-5.12.16`): `dailyActivity_merged.csv` (`940` rows, `15` columns, `33` unique user IDs) and `sleepDay_merged.csv` (`413` rows, `5` columns, `24` unique user IDs).
* **Credibility & Limitations:** First-party personal fitness tracker logs with zero missing values in raw CSVs, but constrained by a 31-day window in 2016, modest user counts (`33` activity users; `24` sleep users), and missing demographic metadata (`age`, `gender`). Notably, `9` of `33` users (`27.3%`) never logged sleep records.

## 3. Data Cleaning & Feature Engineering (Process Phase)
* **Audit & Deduplication:** Confirmed `0` null values in both files and `0` duplicate rows in `dailyActivity_merged.csv` (`940` clean rows); removed `3` exact duplicate rows from `sleepDay_merged.csv` (`413` → `410` clean sleep nights).
* **Date Parsing & Feature Engineering:** Converted `ActivityDate` and `SleepDay` to `datetime`, created a shared `Date` join key and ordered `DayOfWeek` (`Sunday–Saturday`), and engineered `TotalActiveMinutes`, `TotalHoursAsleep`, and `MinutesAwakeInBed`.
* **Merging & User Tiers:** Left-joined `daily_activity` and `sleep_day` on `['Id', 'Date']` (`940` rows × `24` columns) and segmented all `33` users into CDC daily step tiers (`Sedentary <5k`, `Low Active 5k–7.4k`, `Somewhat Active 7.5k–9.9k`, `Active 10k+`).

## 4. Summary of Analysis (Analyze Phase)
| Wellness Dimension | Observed Metric | Benchmark / Correlation | Strategic Implication for Bellabeat |
| :--- | :--- | :--- | :--- |
| **Daily Steps (`n = 940`)** | Mean: `7,637.9` \| Median: `7,405.5` | `78.8%` (`26/33` users) average `<10,000` steps/day | Strong demand for progressive, non-punitive step coaching in the Bellabeat App |
| **User Activity Tiers (`n = 33`)** | Low Active (`5k–7.4k`): `9` (`27.3%`) \| Somewhat Active (`7.5k–9.9k`): `9` (`27.3%`) \| Sedentary (`<5k`): `8` (`24.2%`) | Only `7` users (`21.2%`) reach `Active (10k+)` | `54.6%` sit in the `5k–9.9k` band—prime candidates for achievable step milestones |
| **Sedentary Time (`n = 940`)** | Mean: `991.2 mins` (`~16.5 hrs/day`) \| Median: `1,057.5 mins` | Strong negative correlation with sleep duration (**$r = -0.601$**) | Breaking up prolonged sitting is a primary lever for supporting longer sleep |
| **Intensity & Calories (`n = 940`)** | Lightly Active: `192.8 mins` \| Fairly Active: `13.6 mins` \| Very Active: `21.2 mins` | Calories correlate with Steps ($r = 0.592$) & Very Active ($r = 0.616$) | Light movement makes up most active time; vigorous minutes strongly boost calorie burn |
| **Sleep & Drop-Off (`n = 410`)** | Asleep: `419.2 mins` (`6.99 hrs`) \| In Bed: `458.5 mins` (`7.64 hrs`) | `~39.3 mins` awake in bed/night; `27.3%` (`9/33`) skipped sleep logs | Overnight watch discomfort/charging friction supports Bellabeat Leaf's clip/necklace form |
| **Weekly Rhythm** | Peak Steps: Sat (`8,153`), Tue (`8,125`) \| Lowest Steps: Sun (`6,933`) \| Peak Sleep: Sun (`452.7 mins`) | Sunday sleep is `+33.5 mins` above overall mean | Activity peaks on Saturdays/Tuesdays; Sundays act as a low-step recovery day |

## 5. Visualizations (Share Phase)
![Total Daily Steps vs. Calories Burned](images/bellabeat_chart_0.png)
![Average Daily Steps by Day of Week](images/bellabeat_chart_1.png)
![Sedentary Time vs. Sleep Duration](images/bellabeat_chart_2.png)
![Smart Device Users by Daily Step Activity Tier](images/bellabeat_chart_3.png)

## 6. Top 3 Marketing Recommendations (Act Phase)
1. **Position the Bellabeat Leaf as the "24/7 Comfort-First" Sleep & Wellness Tracker:** Highlight Leaf's lightweight, screen-free jewelry design (wearable as a necklace, clip, or bracelet with long battery life) across Instagram, YouTube, and Facebook video ads as a comfortable alternative to bulky wristwatches for uninterrupted sleep and stress tracking (`27.3%` sleep-log drop-off; `~39.3 mins` awake in bed).
2. **Launch In-App "Move-to-Sleep Better" Sedentary Alerts & Progressive Step Challenges:** Use the **Bellabeat App** to send afternoon movement nudges and progressive step tiers (`7,500 → 10,000` steps) for the `78.8%` of users below `10,000` steps/day, linking reduced sedentary sitting ($r = -0.601$) to better sleep and pairing nudges with **Bellabeat Membership** wind-down and mindfulness routines.
3. **Run Weekend-Targeted Digital Campaigns Around "Saturday Momentum & Sunday Reset":** Schedule Google Display Network and social media campaigns around Saturday active challenges (`8,153` avg steps) and Sunday self-care/mindfulness resets (`452.7` avg sleep mins) synced with stress and menstrual cycle insights in the Bellabeat App.

## Deliverables in This Folder
* [Colab Notebook](bellabeat_wellness_analysis.ipynb)
* [Executive Report](Bellabeat_Wellness_Case_Study_Report.docx)
* [Presentation Deck](Bellabeat_Wellness_Presentation.pdf)
```[cite: 1, 10, 11, 12, 13, 14, 15, 16]

4. Scroll down and click **Commit changes**.

---

### Step 2: Upload Your Bellabeat Notebook, Report & Presentation
1. Inside `02-bellabeat-wellness-case-study`, click **Add file → Upload files**.
2. Upload your Bellabeat notebook (`BELLABEAT_HEALTH_TEMISOLA.ipynb`—or rename it to `bellabeat_wellness_analysis.ipynb` to match the link in `README.md`), `Bellabeat_Wellness_Case_Study_Report.docx`, and `Bellabeat_Wellness_Presentation.pptx` (or export it to `Bellabeat_Wellness_Presentation.pdf` first so GitHub previews it in the browser)[cite: 10, 15, 16].
3. Click **Commit changes**.

---

### Step 3: Create `images/` Inside `02-bellabeat-wellness-case-study` and Upload All 4 PNGs
1. Inside `02-bellabeat-wellness-case-study`, click **Add file → Create new file**.
2. In the filename box, type:
   `images/bellabeat_chart_0.png`
3. Type a word like `chart` in the editor below, scroll down, and click **Commit changes**.
4. Open the new **`images`** folder inside `02-bellabeat-wellness-case-study`, click **Add file → Upload files**, drag in all four downloaded PNGs (`bellabeat_chart_0.png`, `bellabeat_chart_1.png`, `bellabeat_chart_2.png`, `bellabeat_chart_3.png`), and click **Commit changes**[cite: 11, 12, 13, 14].

Once committed, open `02-bellabeat-wellness-case-study/README.md` to confirm all 4 charts render cleanly. Let me know when you're ready for folder `03` (`03-insurance-charges-risk-analysis`)!
