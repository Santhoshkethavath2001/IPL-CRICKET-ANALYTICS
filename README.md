# 🏏 IPL Analytics Dashboard | Power BI

## 📖 Project Overview

The IPL Analytics Dashboard is an interactive Power BI project developed to analyze Indian Premier League (IPL) data across multiple seasons. The dashboard transforms raw match and ball-by-ball datasets into meaningful insights, enabling users to explore team performance, player statistics, match outcomes, venue analysis, and season achievements through dynamic visualizations and advanced DAX calculations.

The primary objective of this project is to provide a comprehensive view of IPL performance trends while demonstrating Power BI, Data Modeling, and DAX expertise.

---

## 🎯 Project Objectives

- Analyze IPL seasons and championship-winning teams.
- Track team performance across different seasons.
- Identify top-performing players using batting and bowling statistics.
- Analyze runs, wickets, fours, sixes, centuries, and half-centuries.
- Provide season-based interactive reporting.
- Create dynamic KPIs and insights using DAX.
- Deliver a user-friendly dashboard experience with navigation controls.

---

## 📂 Dataset Used

### IPL Matches Dataset
Contains:
- Match ID
- Season
- Team 1
- Team 2
- Winner
- Venue
- Match Result

### Ball-by-Ball Dataset
Contains:
- Match ID
- Batter
- Batter Runs
- Bowler Details
- Over Information
- Wicket Information

### Team Reference Dataset
Contains:
- Team Names
- Team Logos
- Team Image URLs

---

## 🔗 Data Modeling

Data modeling was performed by establishing relationships between multiple tables to ensure accurate calculations and filtering.

Relationships were created between:
- IPL Matches and Ball-by-Ball datasets using Match ID.
- Team Reference Table and Match Dataset using Team Names.
- Season data and match information for dynamic filtering.

This relationship model enabled the creation of advanced DAX measures and season-based analytics.

---

## 📊 Dashboard KPIs & DAX Measures

### 🏆 Season Analysis

- Season Winner
- Season Winner Logo
- Runner-Up Team
- Runner-Up Team Logo

These measures dynamically identify the winning and runner-up teams for the selected IPL season using variables, filters, and lookup functions.

---

### 📈 Batting Analysis

- Orange Cap Holder
- Orange Cap Holder Image
- Highest Run Scorer
- Total Runs Scored
- Most Fours Hitter
- Most Fours Hitter Image
- Total Sixes
- Centuries
- Half-Centuries

Advanced DAX calculations were used to identify players with the highest runs, most fours, most sixes, and milestone achievements such as centuries and half-centuries.

---

### 🎳 Bowling Analysis

- Total Wickets Taken
- Bowling Performance Metrics
- Wicket Analysis

DAX measures were developed to analyze wicket-taking performance and bowling statistics throughout IPL seasons.

---

### 🏏 Team Performance Analysis

- Total Matches Played
- Matches Won
- Matches Lost
- No Result Matches
- Total Participating Teams

These measures provide comprehensive insights into team performance and overall success across IPL seasons.

---

### 🏟 Venue Analysis

- Total Venues
- Venue-wise Match Distribution
- Venue Performance Insights

These metrics help understand where matches were played and venue utilization across seasons.

---

## ⚙️ DAX Functions Used

The project extensively utilizes advanced DAX functions, including:

- CALCULATE()
- FILTER()
- COUNTROWS()
- DISTINCTCOUNT()
- SELECTEDVALUE()
- LOOKUPVALUE()
- RELATED()
- SUMMARIZE()
- TOPN()
- MAX()
- VAR
- RETURN

These functions were combined to create season-wise, team-wise, and player-wise performance measures.

---

## 🎨 Dashboard Features

✅ Interactive Season Slicer

✅ Dynamic KPI Cards

✅ Team Performance Analysis

✅ Batting Statistics Dashboard

✅ Bowling Statistics Dashboard

✅ Venue Analysis

✅ Action Buttons for Dashboard Navigation

✅ Interactive Page Navigation

✅ Team Logo Integration

✅ Player Image Integration

✅ Cross Filtering and Drill-Down Functionality

✅ Dynamic DAX-Based Calculations

✅ User-Friendly Dashboard Design

---

## 🚧 Challenges Faced

One of the major challenges during this project was implementing dynamic team logos and player images.

DAX measures were successfully created to retrieve image URLs and map them to players and teams. However, some images were not displayed correctly due to Power BI visual and output limitations.

After multiple attempts using LOOKUPVALUE(), image mapping, and dynamic image retrieval logic, the focus was shifted toward delivering accurate analytical insights and KPI calculations rather than prioritizing image rendering.

Another major challenge was building and validating complex DAX measures involving multiple tables, season filters, player rankings, run calculations, wicket calculations, match statistics, and team performance metrics. Several iterations were required to achieve accurate results and maintain dashboard performance.

---

## 📈 Key Insights Generated

The dashboard enables users to analyze:

- Season Winners and Runner-Up Teams
- Orange Cap Holders
- Highest Run Scorers
- Total Runs Analysis
- Total Wickets Analysis
- Most Fours Hitters
- Most Sixes Hitters
- Centuries and Half-Centuries
- Team Winning Trends
- Match Result Distribution
- Team Performance Comparison
- Venue-Based Analysis
- Season-Wise IPL Performance

---

## 🚀 Skills Demonstrated

- Power BI Dashboard Development
- Data Modeling
- DAX Measure Development
- Sports Analytics
- Business Intelligence
- KPI Design
- Data Visualization
- Data Analysis
- Problem Solving
- Interactive Report Development

---

## 📌 Project Outcome

The IPL Analytics Dashboard successfully converts raw IPL datasets into a powerful and interactive analytical solution. By leveraging advanced DAX calculations, data modeling techniques, KPI development, and interactive visualizations, the dashboard provides meaningful insights into team performances, player achievements, runs, wickets, boundaries, and season outcomes.

This project demonstrates practical expertise in Power BI, DAX, Business Intelligence, and Sports Analytics while solving real-world reporting and analytical challenges.

---

## 👨‍💻 Author

**Your Name**

Data Analyst | Power BI Developer | Business Intelligence Enthusiast
