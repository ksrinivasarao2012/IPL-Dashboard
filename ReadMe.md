# IPL Data Analysis & Power BI Dashboard

## Project Overview

This project presents a comprehensive analysis of Indian Premier League (IPL) cricket data through a consolidated, single-page interactive dashboard. Built with **Microsoft Power BI**, this report allows users to dynamically filter and explore key statistics for IPL seasons, teams, and matches all in one view.

The goal was to create a clean, user-friendly interface that provides high-level insights at a glance while still allowing for season-specific exploration.

---

## Dashboard Features

The single-sheet dashboard is designed for ease of use and quick insights, incorporating the following features:

* **Dynamic Filtering:** The entire report can be filtered by **[e.g., IPL Season]** using an interactive slicer, allowing users to analyze specific years.
    
* **Key Performance Indicators (KPIs):** At the top of the dashboard, you'll find key summary metrics, including:
    * **[e.g., Total Matches]**
    * **[e.g., Total Teams]**
    * **[e.g., Total Seasons Covered]**

* **Interactive Points Table:** A central feature of the dashboard is the detailed points table that updates based on the selected season. It correctly calculates standings based on wins, losses, ties, and no-results for league-stage matches.
    
* **Core Data Visualizations:**
    * A bar chart showing **[e.g., the number of IPL titles won by each team]**.
    * A donut chart analyzing **[e.g., the impact of toss decisions (Field vs. Bat)]**.
    * A tree map visualizing **[e.g., the players with the most "Player of the Match" awards]**.

---

## Dashboard Screenshot

Below is a screenshot of the complete one-page dashboard.  

![Main Dashboard](./dashboard.png)


---

## Data Sources

The dataset used for this project was compiled from multiple CSV files, sourced from platforms like Kaggle.

* `ipl_matches_data_fin.csv`: Contains match-level information.
* `ball_by_ball_data.csv`: Provides detailed ball-by-ball data.
* `players-data-updated.csv`: Contains player information.
* `teams_data.csv`: Contains team information.

---

## Tools and Technologies

* **Microsoft Power BI Desktop:** Used for data modeling, transformation, DAX measures, and dashboard creation.
* **Power Query (M Language):** Used for data cleaning and preparation.
* **DAX (Data Analysis Expressions):** Used to create all the measures for the points table and other KPIs.

---

## How to Use This Project

**Prerequisites:** Microsoft Power BI Desktop.  
1. Clone this repository.  
2. Open the `IPL.pbix` file in Power BI Desktop.  

---

## License

This project is licensed under the MIT License.
# IPL-Dashboard
