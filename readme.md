🛡️ NIBSS Fraud Guard: Real-Time ANN Transaction Monitor
NIBSS Fraud Guard is a production-grade, deep-learning-driven fraud detection application. By utilizing an optimized Artificial Neural Network (ANN) combined with real-time feature engineering, this system bypasses the rigid limitations of classic linear models to safely isolate fraudulent financial transactions from massive payment volumes.

📈 Business Understanding
The Operational Challenge
In financial transaction networks, fraud is a highly adversarial and rare threat. For this platform, fraudulent transactions account for an extreme minority class—comprising only 0.3% of total traffic (3,000 cases out of 1,000,000 transactions).

Standard machine learning models trained on this split fall into the "SMOTE Mirage." They over-correct to the synthetic data, driving a massive wave of false positives that aggressively flags over 25% of legitimate accounts. Operationally, this triggers severe friction for genuine users and overwhelms fraud operations teams with support tickets.

Strategic Objective
The mission of this system is dual-optimization:

Maximize Security (High Recall): Intercept the vast majority of true fraud signatures before clearing settlements.

Minimize Customer Friction (High Precision): Suppress false alarms to ensure an optimal user experience for clean customers.

By deploying a deep ANN and shifting our classification target to an optimized 70% confidence operational threshold, we successfully unlocked a production-ready metric balance:

Precision: 97.24% (Only 15 innocent customers flagged out of ~200,000 validation records)

Recall: 94.00% (Successfully stopping 564 out of 600 real-world fraud attacks)

📊 Data Understanding
The network relies on a strict schema of 24 specialized feature variables mapped immediately to transaction metadata, velocity logs, and cyclical time metrics. The target column is_fraud was excluded from feature scaling to ensure clean validation.
