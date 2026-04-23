# E-Commerce Vendor Risk Scoring Pipeline (ML & Trust & Safety)

## Architecture Overview
This repository contains a full-cycle Machine Learning pipeline designed to detect high-risk vendor transactions and organized e-commerce fraud. The model transitions away from manual Trust & Safety queue processing by deploying a Random Forest algorithm calibrated specifically for the Precision-Recall tradeoff inherent in platform moderation.

## Key Engineering Achievements
* **Ingested & Processed 1M+ Telemetry Events:** Handled a 167MB dataset containing legitimate and fraudulent transaction footprints.
* **Engineered Custom Velocity Metrics:** Designed behavioral tripwires (e.g., `Amount_to_Age_Ratio`, `Is_Night_Risk`). The engineered velocity metric proved to be the **2nd most predictive feature** in the entire AI engine, outperforming raw demographic data.
* **Mastered the Precision/Recall Tradeoff:** Calibrated the model's confidence threshold to **85%**. This significantly reduced the false-positive rate, increasing Precision to 0.44 and saving tens of thousands of innocent customer accounts from being falsely suspended, while maintaining a 95% overall system accuracy.
* **Algorithm:** Random Forest Classifier (100 Estimators, Class-Weight Balanced).
* **Tech Stack:** Python, Pandas, Scikit-Learn, Seaborn, Matplotlib.

## The Logic Audit (Feature Importance)
Unlike "black box" neural networks, this architecture prioritizes explainability for Trust & Safety leadership. The model's logic was audited, proving that transaction velocity (`Amount_to_Age_Ratio`) and `Account Age Days` are the primary indicators of burner accounts and fraud rings, while demographic noise was successfully ignored.

## Deployment Ready
The trained model has been exported via Joblib (`vendor_risk_ml_engine.joblib`) and is ready to be integrated into a live payment API backend for real-time inference.