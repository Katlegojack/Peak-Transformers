Sentinel AI: Intelligent Fraud Detection for Standard Bank
Executive Summary
Sentinel AI is not just a machine learning model; it is an operational decision-support platform designed to protect Standard Bank’s revenue while preserving customer trust. By analyzing transaction patterns in real-time, our system successfully identifies 90.6% of fraudulent activity with a minimal false positive rate of 0.04%, preventing an estimated R3.85 Million in potential fraud losses daily.
Business Impact (Daily Simulation)
Metric
Value
Business Meaning
Fraud Detected
154
Fraudulent transactions successfully intercepted before loss.
Legitimate Protected
127,027
Genuine customers experienced zero friction or interruption.
False Alarms
56
Only 0.04% of legitimate users faced additional verification (OTP/Biometric).
Money Saved
~R3.85M
Estimated value of prevented fraud based on average transaction size.
Missed Fraud
16
The remaining risk exposure requiring continuous model tuning.
How It Works
Instead of binary "Block/Allow" decisions, Sentinel AI uses a probabilistic workflow:
XGBoost Model: Assigns a risk probability to every transaction based on features like orig_balance_diff, amount, and type.
Business Rules Engine: Routes transactions dynamically:
<30% Risk: Approved instantly.
30–70% Risk: Trigger step-up authentication (OTP/FaceID).
>70% Risk: Held for analyst review.
Explainability: Provides analysts with specific reasons for flags (e.g., "Origin balance emptied + High-value CASH_OUT"), reducing investigation time by prioritizing high-risk cases.
Key Performance Indicators
Detection Rate: 90.59% (Recall)
Precision: 73.33% (High confidence in flagged alerts)
Customer Friction: <1% unnecessary interventions
Operational Efficiency: Analysts focus only on the top 10% highest-risk alerts rather than reviewing all suspicious activity manually.
Conclusion
Sentinel AI shifts the conversation from technical accuracy to business outcomes. It delivers reduced financial losses, faster operational response times, and stronger regulatory compliance without compromising the genuine customer experience.
