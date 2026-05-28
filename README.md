# loan-portfolio-analysis
Bank loan portfolio analysis with borrower segmentation and risk insights. Key finding: credit history is the strongest approval predictor (79% vs 8%). Stack: Python, Pandas, Seaborn.
📊 About
Comprehensive analysis of a bank's loan portfolio with borrower segmentation and risk reduction recommendations.
🎯 Goal
Identify key factors behind loan approval decisions and determine the most promising customer segments.
📁 Data

Source: Kaggle (Loan Prediction Dataset)
Features: income, loan term, gender, marital status, credit history, region

🛠️ Stack
Python Pandas Matplotlib Seaborn
🔍 What was done

Data cleaning: median and mode imputation across 6 key fields
Segmentation by education, region, and income
Correlation analysis, boxplots, pivot tables
Application volume and portfolio growth trend analysis
Final dashboard with 4 charts

📌 Key Findings

Approval rate: 68.7%; average loan amount: ~145K
Credit history is the strongest predictor: 79% approval with history vs 8% without (10x difference)
Most promising region: Semiurban (76–77% approval rate)
Recommendation: offer starter credit cards to customers with no credit history
