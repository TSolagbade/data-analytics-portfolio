# Cyclistic Bike-Share Case Study: Navigating Speedy Success
**Author:** Temisola T. Solagbade | **Role:** Junior Data Analyst | **Tools:** Python (Pandas, Matplotlib, Seaborn), Google Colab

## 1. Business Task & Stakeholders (Ask Phase)
Cyclistic operates a fleet of 5,824 geotracked bicycles across 692 docking stations in Chicago. While pricing flexibility attracts broad usage, annual members are substantially more profitable than casual riders. Marketing Director **Lily Moreno** and the **Cyclistic Executive Team** tasked the analytics team with answering: **How do annual members and casual riders use Cyclistic bikes differently?** to guide targeted membership-conversion strategies.

## 2. Data Sources & Privacy (Prepare Phase)
* **Datasets:** Public historical Divvy bike-share trip logs licensed via Motivate International Inc.: `Divvy_Trips_2019_Q1.csv` (`365,069` rows, `12` columns) and `Divvy_Trips_2020_Q1.csv` (`426,887` rows, `13` columns), totaling `791,956` raw Q1 trip records across January–March 2019 and 2020.
* **Credibility & Privacy (ROCCC):** Reliable, original, comprehensive, and cited directly from the municipal bike-share operator. All personally identifiable information (PII) is excluded, and deprecated 2019 demographic fields (`gender`, `birthyear`) and `tripduration` were dropped when harmonizing schemas.

## 3. Data Cleaning & Feature Engineering (Process Phase)
* **Schema Harmonization:** Renamed Q1 2019 columns to match Q1 2020 (`trip_id` → `ride_id`, `bikeid` → `rideable_type`, `start_time` → `started_at`, `end_time` → `ended_at`, `from_station_name/id` → `start_station_name/id`, `to_station_name/id` → `end_station_name/id`, `usertype` → `member_casual`), cast IDs to strings, and stacked both quarters (`791,956` rows).
* **Label Standardization:** Consolidated four `member_casual` labels into two standardized categories: `Subscriber` (`341,906`) + `member` (`378,407`) → `member` (`720,313` pre-filter); `Customer` (`23,163`) + `casual` (`48,480`) → `casual` (`71,643` pre-filter).
* **Feature Engineering & Quality Control:** Parsed timestamps and created `date`, `month`, `day`, `year`, `day_of_week` (ordered Sunday–Saturday), `start_hour`, `ride_length` (seconds), and `ride_length_min` (minutes). Removed `3,767` invalid records (`"HQ QR"` test dispatches, `ride_length <= 0`, and duplicate `ride_id`s), leaving **`788,189` clean trips** with zero missing values.

## 4. Summary of Analysis (Analyze Phase)
| Metric / Dimension | Annual Members | Casual Riders | Key Behavioral Contrast |
| :--- | :--- | :--- | :--- |
| **Total Clean Q1 Rides** | `720,312` (`91.39%`) | `67,877` (`8.61%`) | Members generate >10× total Q1 trip volume |
| **Mean Ride Duration** | `13.25 mins` (`795 sec`) | `89.55 mins` (`5,373 sec`) | Casual mean is `6.8×` longer (skewed by extended rentals) |
| **Median Ride Duration** | `8.47 mins` (`508 sec`) | `23.22 mins` (`1,393 sec`) | Typical casual rides are `2.7×` longer than member trips |
| **Peak Days** | Tue (`127,974`), Thu (`125,228`), Wed (`121,902`) | Sun (`18,652`), Sat (`13,473`), Fri (`8,013`) | `47.3%` of casual trips happen on weekends; members drop >50% |
| **Peak Hours** | `8:00 AM` & `5:00 PM` | `1:00 PM – 5:00 PM` | Bi-modal weekday commute spikes vs. afternoon leisure curve |
| **YoY Q1 Growth (2019→2020)** | `341,906` → `378,406` (`+10.7%`) | `23,163` → `44,714` (`+93.0%`) | Casual Q1 volume nearly doubled in 2020, surging every March |
| **Top Start Stations** | Canal St & Adams St (`13,799`), Clinton St & Washington Blvd (`13,434`) | Streeter Dr & Grand Ave (`2,749`), Lake Shore Dr & Monroe St (`2,732`) | Downtown transit/office hubs vs. lakefront parks & attractions |

## 5. Visualizations (Share Phase)
![Total Rides by Day of Week](images/cyclistic_chart_0.png)
![Average Ride Duration by Day of Week](images/cyclistic_chart_1.png)
![Hourly Ridership Trends](images/cyclistic_chart_2.png)
![Share of Total Q1 Rides](images/cyclistic_chart_3.png)

## 6. Top 3 Recommendations (Act Phase)
1. **Launch a Tiered "Weekend & Leisure" Annual Pass:** Introduce a lower-cost Weekend/Off-Peak Annual Membership and an in-app *"Upgrade & Save"* prompt after a casual rider's second single-ride or full-day pass, targeting the `47.3%` weekend casual cohort (`~24–27 min` median duration).
2. **Deploy Geo-Targeted Digital & Dock-Side Campaigns at Top Leisure Hubs:** Place QR-code dock signage and run geofenced social/in-app ads at the top five casual waterfront and park stations (*Streeter Dr & Grand Ave*, *Lake Shore Dr & Monroe St*, *Shedd Aquarium*, *Millennium Park*, *Michigan Ave & Oak St*) during weekend afternoons (`1:00 PM – 5:00 PM`) with a first-year membership discount.
3. **Run a March/April "Spring Commuter Trial" Campaign:** Capitalize on March seasonal momentum (`24,615` casual rides in March 2020; `+93.0%` YoY Q1 casual growth) by offering casual riders a 14-day weekday commuter trial or discounted annual bundle promoted near downtown rail corridors (*Canal St & Adams St*, *Clinton St*).

## Deliverables in This Folder
* [Colab Notebook](cyclistic_bike_share_analysis.ipynb)
* [Executive Report](Cyclistic_Bike_Share_Case_Study_Report.docx)
* [Presentation Deck](Cyclistic_Bike_Share_Presentation.pdf)
```[cite: 1, 6, 7]

---
