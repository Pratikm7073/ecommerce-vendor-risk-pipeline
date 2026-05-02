# 🛡️ Automated Fraud Detection & Vendor Risk ML Engine

## 📖 Project Overview
This repository contains a complete end-to-end Machine Learning pipeline designed to identify anomalous behaviors and detect fraudulent e-commerce transactions. Built with a focus on **Trust & Safety** and **Risk Operations**, the engine ingests large-scale telemetry data, engineers behavioral "tripwires," and deploys a calibrated Random Forest classifier to automate threat detection.

The final model is calibrated to a strict 85% confidence threshold to aggressively filter false positives and reduce manual alert fatigue for operational analysts, before being packaged for backend API integration.

## 🚀 Core Pipeline Architecture

The pipeline is broken down into 9 modular phases:

*   **Phase 1-3: Data Ingestion & Threat Landscape Analysis**
    *   Processes over 1.04 million transaction records.
    *   Executes automated data cleansing to remove corrupted telemetry (e.g., negative customer ages) and handles infinite values.
    *   Visualizes the mathematical distribution of Safe vs. Fraudulent transactions.
*   **Phase 4-5: Feature Engineering (Behavioral Tripwires)**
    *   **The Midnight Strike (`Is_Night_Risk`):** Flags transactions occurring between 00:00 and 05:00.
    *   **The Burner Account (`Is_New_Account_Risk`):** Identifies high-risk accounts younger than 120 days.
    *   **The Aggression Metric (`Amount_to_Age_Ratio`):** Calculates transaction velocity by dividing the transaction amount by the account age, identifying fraudsters attempting to maximize purchases before containment.
*   **Phase 6-7: AI Engine Training & Logic Audit**
    *   Splits data into an 80/20 Train/Test architecture using stratified sampling to maintain class balance.
    *   Trains a `RandomForestClassifier` (100 estimators, max_depth=10) with penalized weights for missed fraud.
    *   Extracts and visualizes **Feature Importance** to audit the AI's logic, proving that `Account Age Days` and the engineered `Amount_to_Age_Ratio` are the highest-signal indicators of fraud.
*   **Phase 8: Threshold Calibration**
    *   Overrides the default 50% binary classification threshold.
    *   Implements a strict **85% confidence threshold** (Corporate Policy enforcement) to aggressively reduce false positives and ensure high-fidelity alerts for operational teams.
*   **Phase 9: Production Deployment**
    *   Packages the trained architecture as `vendor_risk_ml_engine.joblib` for seamless handoff and integration into live payment and SOC monitoring APIs.

## 📊 Tech Stack
*   **Language:** Python 3
*   **Data Processing:** Pandas, NumPy
*   **Machine Learning:** Scikit-Learn (Random Forest)
*   **Data Visualization:** Matplotlib, Seaborn
*   **Deployment:** Joblib

## ⚙️ How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/fraud-detection-ml-engine.git](https://github.com/your-username/fraud-detection-ml-engine.git)
   cd fraud-detection-ml-engine
