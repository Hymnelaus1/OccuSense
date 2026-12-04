# OccuSense – Room Occupancy Estimation

ENG345 Machine Learning term project, Gebze Technical University, Electronics Engineering Department.

We estimate the **number of people in a room (0, 1, 2 or 3)** from low-cost, privacy-friendly environmental sensors (temperature, light, sound, CO2 and PIR motion), so that ventilation and lighting can follow real demand without cameras or microphones that record speech.

## Team

| Member | Student ID | Main responsibilities |
|---|---|---|
| Nisa Bekci | 220102002081 | EDA and visualizations, Random Forest, PCA and sensor-removal tests |
| Orhan Haluk Taşcıoğlu | 220102002014 | Repository and README, data cleaning, feature engineering, baselines, XGBoost, error-cost evaluation |

## Repository structure

```
├── data/
│   ├── README.md                 # source, data dictionary, quality notes
│   └── raw/Occupancy_Estimation.csv
├── src/
│   └── progress_analysis.py      # EDA, features, day-based CV, all models, figures
├── results/
│   ├── figures/                  # plots used in the reports
│   └── tables/                   # results.csv, ablation.csv, sensor_stats.csv, numbers.json
├── reports/                      # proposal and progress report (PDF)
├── notebooks/                    # exploratory notebooks
├── requirements.txt
└── README.md
```

## How to run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
python src/progress_analysis.py data/raw/Occupancy_Estimation.csv results
```

The script takes about 30 seconds and writes the figures and tables to `results/`.

## Method (so far)

- **Preprocessing:** Date + Time → timestamp; data split into 8 continuous segments at gaps > 2 min; no imputation or outlier removal needed; `StandardScaler` inside the pipeline for scale-sensitive models.
- **Feature engineering (21 features):** averages / max / spread over the 4 sensor nodes, number of lamps on, any-PIR flag, 2.5- and 5-minute rolling means, CO2 and temperature changes, lag features, time of day (sin/cos; tested and dropped). All features use only past readings.
- **Validation:** consecutive readings are almost identical, so random splits leak. We use **3 day-based folds**, each holding out one occupied day plus empty days (plain leave-one-day-out is not possible because 4 of 7 days are completely empty).
- **Metrics:** macro-F1 (main), accuracy, per-class recall, and two error rates: occupied predicted as empty (comfort loss) and empty predicted as occupied (wasted energy).

## Results (progress report, Week 11)

Day-based CV, pooled out-of-fold predictions, default hyperparameters:

| Model | Raw 16 sensors – Macro-F1 | Raw + engineered – Macro-F1 |
|---|---|---|
| Majority class | 0.224 | – |
| Logistic Regression | 0.763 | 0.716 |
| Gaussian NB | 0.662 | 0.668 |
| KNN (k=5) | 0.792 | 0.807 |
| Decision Tree | 0.648 | 0.789 |
| SVM (RBF) | 0.767 | 0.820 |
| **Random Forest** | 0.795 | **0.902** |
| XGBoost | 0.746 | 0.858 |

Known weakness: on 10 January, 3 people sit in the room with very low light, and most of those samples are predicted as empty because the models rely heavily on light. Next step: a two-stage model (presence from PIR / sound / CO2 change, then count).

## Roadmap

- [x] Week 8 – Repository, data download and cleaning
- [x] Week 9–10 – EDA, feature engineering, baselines
- [x] Week 11 – Random Forest / XGBoost first results, progress report
- [ ] Week 12–13 – Hyperparameter tuning (GridSearchCV on day folds), two-stage model, PCA, sensor removal, error-cost score
- [ ] Week 14 – Final report (IEEE), presentation
- [ ] Week 15 – Demo
- [ ] Optional – ESP32/STM32 sensor test bench to collect new data and test the model

## References

- Room Occupancy Estimation [Dataset]. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation
- Candanedo L. M., Feldheim V. Accurate occupancy detection of an office room from light, temperature, humidity and CO2 measurements using statistical learning models. *Energy and Buildings*, 112, 2016, pp. 28–39.
- Chen T., Guestrin C. XGBoost: A scalable tree boosting system. *KDD*, 2016, pp. 785–794.
- Pedregosa F., et al. Scikit-learn: Machine learning in Python. *JMLR*, 12, 2011, pp. 2825–2830.
