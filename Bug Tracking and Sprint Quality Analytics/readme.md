# Bug Tracking & Sprint Quality Analytics

## 📌 Project Overview
This project analyzes historical software bug tracking data to evaluate **sprint quality**, defect resolution efficiency, and engineering bottlenecks. By uncovering patterns in bug severity, resolution times, and sprint workflows, this analysis provides actionable insights to help Agile/Scrum teams improve code quality and optimize delivery timelines.

## 📊 Dataset
* **File:** `bug_tracking_cleaned_dataset.csv` (~916 KB)
* **Description:** A cleaned and preprocessed dataset containing bug tracking logs, ready for exploratory data analysis (EDA) and visualization.
* **Typical Key Features:
  * Bug ID 
  * Severity
  * Sprint Number
  * Status (Open, In Progress, Resolved, Closed)
  * Reported Date & Resolution Date
  * Assigned Team

## 🛠️ Tools & Technologies
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Core Libraries:** Pandas, NumPy, Matplotlib, Seaborn *(add any others you used, e.g., Plotly, Scikit-learn)*

## 🔍 Methodology / Workflow
1. **Data Cleaning & Preprocessing:** Verified data types, handled missing values/duplicates, and formatted timestamps to produce `bug_tracking_cleaned_dataset.csv`.
2. **Exploratory Data Analysis (EDA):** Examined bug distribution across priorities, components, and sprints.
3. **Sprint Quality Metrics:** Analyzed defect density, backlog trends, and resolution turnaround times (MTTR - Mean Time to Resolve).
4. **Visualization & Insights:** Generated charts in the Jupyter Notebook to highlight systemic bottlenecks and quality trends.

## 💡 Key Findings & Insights
* **Resolution Efficiency:**Avg 13.59 days to fix (median 11.0); Blockers average 18.48 days (fastest: QA Automation at 15.2d, slowest: Core Web at 21.4d & Platform at 19.5d).
* **Sprint Bottlenecks:** Avg 130 bugs/sprint (peak 149 in Sprint 22), avg 6.11 blocked hours, and Atlas leads volume (26.35%) and escapes (13.05%), alongside 10.99% Prod test failure and 361 Unknown-environment logs.
* **Root Cause :** Code Defects (34.7%), Requirements Gaps (14.4%), Test Gaps (13.2%), Environment Issues (11.5%), and Data Issues (10.0%).

## 🚀 Recommendations & Business Impact
*(Tailor these to match your notebook's conclusions)*
* **Prioritize Automated Testing:** Focus regression testing on the highest-defect modules identified in the analysis.
* **Sprint Planning Adjustments:** Allocate dedicated buffer capacity for bug fixes in high-risk sprints to prevent rollover.
* **Triage Optimization:** Streamline assignment workflows for high-severity tickets to reduce resolution lag.
