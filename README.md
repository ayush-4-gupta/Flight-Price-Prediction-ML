# Flight Price Prediction (PRCP-1025)

An end-to-end machine learning regression project that predicts flight ticket fares based on **10,682 flight records** (after dropping 1 null row) across Indian airlines, routes, journey dates, departure/arrival times, durations, and number of stops.


## Key Highlights
- **Dataset:** 10,683 raw rows × 11 columns (`10,682` cleaned rows, `30` features after encoding)
- **Feature Engineering:**
  - Extracted `Journey_day` and `Journey_month` from `Date_of_Journey`
  - Extracted `Dep_hour`, `Dep_min`, `Arrival_hour`, and `Arrival_min` from time columns
  - Standardized and parsed inconsistent `Duration` strings into `Duration_hours` and `Duration_mins`
  - Mapped ordinal `Total_Stops` (`non-stop` to `4 stops`) into integers `0–4`
  - Applied One-Hot Encoding (`pd.get_dummies`) to `Airline`, `Source`, and `Destination`
  - Dropped redundant/uninformative columns (`Route`, `Additional_Info`)
- **Includes:** Reusable `predict_flight_price(...)` function for unseen flight inputs


## Model Benchmark Results

| Model | R² Score | MAE (₹) | RMSE (₹) |
| :--- | :---: | :---: | :---: |
| **Random Forest Regressor** | **0.7975** | **1,176.17** | **2,089.37** |
| Linear Regression (Baseline) | 0.6196 | 1,972.94 | 2,863.97 |

## Recommendation
**Random Forest Regressor** is selected for production because it explains nearly **80%** of the variance in flight prices (vs. ~62% for Linear Regression) and significantly lowers prediction error by capturing non-linear interactions between airline, stops, timing, and duration.

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/ayush-4-gupta/Flight-Price-Prediction-ML.git](https://github.com/ayush-4-gupta/Flight-Price-Prediction-ML.git)
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Place `Flight_Fare.xlsx` in the project directory (available from the [Flight Fare dataset archive](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/flight-fare.zip)) and run the Jupyter notebook.

## Author
**Ayush Gupta** — QA Engineer | IBAC Certified Data Scientist & AI Engineer  
[GitHub](https://github.com/ayush-4-gupta)
