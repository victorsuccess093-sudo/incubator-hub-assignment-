Building Insurance Claim Prediction: A Data Science Approach
Project Overview
As the Lead Data Analyst for this project, I developed a predictive model to determine the probability of a building having at least one insurance claim during a specific coverage period. In the insurance industry, accurately assessing risk is critical for financial stability and competitive pricing. My goal was to move beyond simple intuition and use building characteristics—such as size, age, and location—to quantify risk mathematically.

The Problem
The company needed a way to identify high-risk buildings before a policy is approved. The dataset presented several challenges, including missing values and inconsistent data entry in the window count records. Furthermore, the dataset was imbalanced, as insurance claims are relatively rare events (only 23% of buildings in the set had claims).

My Workflow & Methodology
1. Data Cleaning and Preprocessing
I personally handled the end-to-end data pipeline. This included:

Cleaning inconsistent entries: I resolved issues in the NumberOfWindows column, converting symbols and ranges into a standardized numeric format.

Imputation: I used statistical measures (median and mode) to fill missing values in Building Dimension and Date_of_Occupancy.

Feature Engineering: I utilized LabelEncoder to transform categorical data into formats suitable for machine learning and StandardScaler to ensure all features were evaluated on an equal scale.

2. Exploratory Data Analysis (EDA)
I conducted a deep dive into the data to find actionable insights. My primary discovery was that Building Dimension is the strongest predictor of risk; larger buildings show a significantly higher average claim rate than smaller structures.

3. Model Development & Evaluation
I implemented and compared four distinct machine learning models:

Logistic Regression (Baseline)

Random Forest (Ensemble)

K-Nearest Neighbors (Similarity-based)

Gradient Boosting (Optimized)

The Gradient Boosting model emerged as the winner with an AUC score of 0.696, proving to be the most reliable tool for distinguishing between "Safe" and "Risky" buildings.

Business Impact
By applying this model, the company can automate the approval of low-risk policies while flagging any building with a Risk Probability higher than 50% for a physical inspection. This strategy optimizes operational costs and significantly reduces the risk of unexpected payouts.

Technologies Used
Language: Python

Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

Environment: Jupyter Notebook

Would you like me to also provide the specific "Usage" instructions to add to the bottom of this GitHub README?
