# Phishing URL Detection & Risk Screening Tool

A real-time web tool that helps users and organizations verify suspicious website links before clicking, reducing exposure to credential theft and online fraud.

## Business Problem & Solution
Phishing links frequently imitate legitimate corporate and telecom portals using deceptive subdomains, unusual URL lengths, and special characters. This application extracts key structural indicators from any pasted URL and classifies its risk level in seconds using a trained **Random Forest** model (**97.83% accuracy**).

## Key Capabilities
* **Instant Link Screening:** Paste any URL into the browser interface for an immediate Legitimate vs. Phishing assessment.
* **Data-Driven Accuracy:** Evaluated across 3,000 URLs, outperforming baseline Decision Tree and Logistic Regression models.
* **Accessible Interface:** Built with **Streamlit** so non-technical team members can check links without running code.

## Tools & Technologies
* **Python** (Pandas, NumPy, Scikit-learn)
* **Streamlit** (Interactive Web UI)

## How to Run Locally
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   streamlit run URL.py
