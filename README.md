# Hotel Booking Cancellation Analysis

Analysis of about 119,000 hotel bookings (two hotels in Portugal, 2015–2017) to find which bookings are most likely to be cancelled, plus a Random Forest model that predicts cancellation.

**Tools:** Python (pandas, scikit-learn, matplotlib), Google Colab
**Data:** [Hotel Booking Demand on Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand). Check the dataset page for its license. The CSV is not included in this repo.
**Dashboard:** [link]

## Questions

1. Does the cancellation rate differ by hotel type?
2. Are longer lead times linked to more cancellations?
3. Which booking channels cancel the most?
4. Which arrival months have higher cancellation rates?

## Data preparation

- Dropped `company` (94% missing). Filled `agent` and `children` with 0 and `country` with "Unknown".
- Dropped `reservation_status` and `reservation_status_date` because they reveal the outcome (data leakage).
- About 27% of rows are exact duplicates, and the data has no booking ID, so I could not tell whether they are repeated bookings or separate bookings with the same details. Every result below is reported on both the full data and a de-duplicated version.

## Findings (all bookings / duplicates removed)

| Question | Result |
|---|---|
| Overall cancellation rate | 37.0% / 27.3% |
| 1. Hotel type | City Hotel 41.7% / 29.8%, Resort Hotel 27.8% / 23.3% |
| 2. Lead time | 0–7 days 9.6% / 8.4%, rising to 180+ days 57.0% / 39.4% |
| 3. Channel | Online TA 36.7% / 35.2%, Direct 15.3% / 14.7% |
| 4. Month | April–August higher than November–February in both versions |

- **Lead time shows the clearest pattern.** The rate rises at every step, in both versions.
- **City Hotel is higher than Resort Hotel in both versions,** but the gap shrinks from 14 to 6.5 points once duplicates are removed.
- **Online TA is high and stable; Direct and Corporate are low.** Groups (61.1% vs 25.8%) and Offline TA/TO (34.3% vs 14.6%) change a lot when duplicates are removed, so I do not rank them.
- **Month matters less than lead time.** September–October differ between the two versions, so I make no claim about them. July and August cover three years, the other months two.

![Charts](charts.png)

## Model

Random Forest (200 trees) predicting `is_canceled` on the de-duplicated data (86,138 rows after also dropping `assigned_room_type`), 80/20 stratified split, 17,228 test bookings. I dropped `assigned_room_type` because the assigned room is only known at check-in, not when the booking is made.

| Metric | Value |
|---|---|
| Baseline (always predict "not cancelled") | 72.5% accuracy |
| Decision Tree | 79.9% accuracy |
| **Random Forest** | **84.6% accuracy** |
| Precision / recall for cancelled bookings | 77.3% / 62.6% |
| ROC-AUC | 0.904 |
| 5-fold cross-validation accuracy | 84.6% (± 0.2) |

The model finds about 6 in 10 cancellations and is right about 3 in 4 times when it flags one. The largest feature groups were `country`, `lead_time`, `adr` and `agent`. Impurity-based importance can overstate columns with many categories such as `country` and `agent`, so I read it as a rough guide only.

![Feature importance](feature_importance.png)

## Limitations

- Results show association, not cause.
- Two hotels in one country over two and a half years may not generalize.
- Duplicate handling changes some conclusions (see above).
- The split is random, not by time, so real-world performance on future bookings may be lower.
- Some fields, such as `booking_changes`, may be recorded after the booking is made, which could make the model look slightly better than it would at booking time.

## Possible business action

Bookings made more than 90 days ahead carry a higher cancellation risk. A deposit or a reminder before arrival could be tested. This is a hypothesis, not a proven effect.

## Files

- `hotel_cancellation_analysis.ipynb`: full analysis, runs top to bottom
- `charts.png`, `feature_importance.png`: figures
- `hotel_cancellation_summary.xlsx`: summary tables

## Note on tools

I used an AI assistant for explanations, code review and help with the dashboard page. I chose the questions and the data cleaning decisions and interpreted the results myself.
