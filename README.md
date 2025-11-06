# Analytics of ML Features Usage in IDEs

## Overview
This project analyzes user activity data from IDEs over a three-month period (March 2025 – May 2025), focusing on usage of large language model (LLM) features, licenses, and user behavior. The goal is to extract meaningful insights about user activity, spending, and feature adoption, and to provide actionable recommendations.

---

## Dataset
The dataset contains anonymized daily user activity:

| Column        | Description |
|---------------|-------------|
| `uuid`        | User identifier |
| `day_id`      | Date of activity (daily aggregated) |
| `license`     | User license type (`Enterprise`, `Premium`, `Standard`, `Basic`) |
| `model`       | LLM model used |
| `feature`     | Feature used within IDE |
| `requests_cnt`| Number of requests made by the user on that day |
| `spent_amount`| Number of credits spent |

**Dataset file:** `dataset/da_internship_task_dataset.csv`

---

## Requirements
Python 3.11 (or higher) with the following packages:

```
pandas
numpy
matplotlib
seaborn
scipy
```

You can install dependencies via:
```
pip install -r requirements.txt
```

## Project Setup & Instructions

Clone the repository
First, clone the repository to your local machine:

```
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```
Set up a virtual environment:

Create a virtual environment to isolate project dependencies:

```
python -m venv .venv
```

```python -m venv .venv
source .venv/bin/activate  # Linux / Mac
.venv\Scripts\activate     # Windows
```

Install dependencies:
```
pip install -r requirements.txt
```

Run the analysis notebook:

Open featureUsage.ipynb in VSCode or JetBrains Datalore.

Make sure the dataset CSV is in the dataset/ folder.

Execute all cells sequentially to generate summaries, plots, and statistical tests.


### Insights and recommendations are summarized in report.pdf.

## Analysis Highlights

User Activity: Median daily requests vary significantly by license type.

Feature Adoption: Certain features are used predominantly with specific models.

Top Users: Identified the top 10 most active users by requests.

Statistical Tests: Mann–Whitney U test confirms significant differences in requests between Basic and Premium users.

Time Series Analysis: Weekly and daily usage trends show spikes and dips in activity over time.

Recommendations & Initiatives

Feature Prioritization: Focus QA and monitoring on critical features with high usage.

Discrepancy Investigation: Research usage differences between models for certain features.

User Retention: Implement perks for top users and targeted upsells for Basic users.

Monitoring: Maintain weekly usage monitoring to detect potential infrastructure or feature issues.
