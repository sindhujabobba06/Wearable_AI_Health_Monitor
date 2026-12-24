# Wearable_AI_Health_Monitor
Wearable IoT data audit, XGBoost benchmarking, SHAP/LIME explainability, and Flask /predict prototype.
End-to-end Colab prototype auditing `healthcare_iot_target_dataset.csv` (200 rows; ID, timestamp, redundant battery, and target-adjacent columns removed to prevent leakage).

## 5-Fold Stratified CV Benchmark
| Model | Accuracy | F1 | ROC-AUC |
| --- | --- | --- | --- |
| Baseline (Majority) | 0.565 | 0.722 | 0.500 |
| Random Forest | 0.505 | 0.572 | 0.508 |
| XGBoost | 0.520 | 0.593 | 0.522 |

 ## Explainability & Serving Check
 **SHAP & LIME:** Embedded in `wearable_AI.ipynb` (shows telemetry/sensor features alongside vitals, highlighting small-sample artifacts).
  **Flask `/predict` smoke test:** Returned `{'prob': 0.2929, 'status': 'Healthy'}` on test row `0`.
