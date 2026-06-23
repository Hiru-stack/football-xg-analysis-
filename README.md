# ⚽ Premier League xG Analytics  
### *Data-Driven Football Performance Analysis in R*

> A football analytics project that evaluates **finishing efficiency across the English Premier League** using Expected Goals (xG) vs Actual Goals.

This project replicates the type of analytical workflows used in modern football clubs for **scouting, performance evaluation, and tactical insights**.

---

## 📌 What This Project Does

- Compares **Expected Goals (xG)** vs **Actual Goals**
- Identifies teams that:
  - 🎯 Overperform (clinical finishing / high efficiency)
  - ❌ Underperform (poor conversion despite chances)
- Measures attacking efficiency using **Goals − xG**
- Visualizes team performance trends across the EPL

---

## 📊 Key Insight

Football performance is not just about scoring goals — it’s about **how many goals you *should* have scored**.

This project helps answer:
- Who is finishing above expectation?
- Who is wasting chances?
- Which teams are statistically over/underperforming?

---

## 🧠 Analytical Approach

- xG vs Goals scatter analysis (performance vs expectation line)
- Finishing efficiency ranking (Goals − xG)
- Comparative visualization of EPL teams

---

## 🛠️ Tech Stack

- **Language:** R  
- **Libraries:** tidyverse, ggplot2, dplyr, grid  
- **Data Source:** FBref via worldfootballR  
- **Visualization:** ggplot2 + grid layout system  

---

## 📁 Project Structure

premier-league-xg-analysis/
├── outputs/
│   └── epl_xg_analysis_plots.png
├── scripts/
│   └── epl_analysis.R
└── README.md

---

## 📈 Visualization Output

Includes:
- ⚽ Actual Goals vs Expected Goals scatter plot
- 📊 Team finishing efficiency ranking chart  
- 🧩 Combined high-resolution analytics dashboard

---

## 🚀 How to Run This Project

# Install dependencies
install.packages("tidyverse")
install.packages("devtools")

# Install football data package
devtools::install_github("JaseZiv/worldfootballR")

# Clone repository
git clone https://github.com/your-username/premier-league-xg-analysis.git

# Run analysis
source("scripts/epl_analysis.R")

---

## 🎯 Why This Project Matters

This project demonstrates:

- Real-world sports analytics workflow
- Data cleaning + transformation in R
- Statistical performance evaluation
- Data storytelling through visualization

It’s directly aligned with:
- Football analytics roles ⚽  
- Data science portfolios 📊  
- Sports performance analysis careers 📈  

---

## 🔥 Future Improvements

- Add player-level xG analysis  
- Build interactive Shiny dashboard  
- Include match-by-match trend tracking  
- Add predictive modeling for future performance  
