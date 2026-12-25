# Global Olympic Sports Performance Analysis (1992–2026)

**Live Tableau Dashboard:** [Open on Tableau Public](https://public.tableau.com/views/GlobalOlympicSportsPerformanceAnalysis_17970729409170/OlympicPerformanceStory1992-2026?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## About the Project
I built this Tableau project to explore Olympic performance across 18 Summer and Winter Games from 1992 to 2026, covering 60 countries and 50 sports. The goal was to look beyond just raw medal counts and see which sports give the best return per athlete, how sports funding connects to actual medals won, and how host nations perform at home.

## Data Used
The workbook connects three tables stored in `Olympic_Performance_1992_2026_Master.xlsx`:
- **medal_results** – Medal outcomes (Gold, Silver, Bronze), sports, events, year, season, region, and host flags.
- **athletes** – Athlete profiles including age, gender, height, weight, country, and Olympic appearances.
- **sports_investment** – Country-level funding, grant amounts, cost per medal, and medal efficiency percentage.

## What's Inside the Workbook
- **Avg Medals by Sport** – Horizontal bar chart comparing average medals per athlete across sports.
- **Country Medal Performance** – Stacked bar chart breaking down Gold, Silver, and Bronze totals by country.
- **Medal Trend (1992–2026)** – Line chart tracking overall medal counts over time.
- **Investment vs Medals** – Bubble chart comparing funding against medal totals to spot high-ROI countries.
- **Regional Efficiency** – Pie chart showing average medal efficiency by region.
- **Olympic Host Medals** – Bar chart comparing how host countries perform.
- **Regional Sport Distribution** – Donut chart showing the share of total medals won by each region.

I organized these into two focused dashboards (**Global & Sport Performance** and **Investment & Regional Efficiency**), a single combined overview dashboard, and a 3-point story walking through the findings from three perspectives:
1. **NOC Strategy (Ms. Priya)** – Finding high-yield sports and benchmarking country totals.
2. **Investment Analysis (Mr. Carlos)** – Reviewing funding ROI and regional efficiency.
3. **Historical Trends (William Robert)** – Looking at medal waves over time and home-advantage effects.

## Main Takeaways
- **Top overall countries:** The United States (735) and China (696) lead total medal volume.
- **High-yield sports:** Biathlon (2.429), Alpine Skiing (2.351), Curling (2.277), and Freestyle Skiing (2.262) show the highest average medals per athlete.
- **Trends over time:** Total medals dipped to 305 in 2000, peaked at 363 in 2020, and stood at 334 in 2026.
- **Regional efficiency:** South America stands out on efficiency (49.64%), while Europe and Asia take the largest share of total medals.
- **Host advantage:** Hosting consistently lifts performance, with Japan (105), the USA (100), and China (93) leading host medal counts.

## Files in This Repo
- `GlobalOlympicSportsPerformanceAnalysis.twbx` – Packaged Tableau workbook
- `Olympic_Performance_1992_2026_Master.xlsx` – Source dataset
- `Documentation.md` – Project overview and live link

## How to Explore
Open the [Tableau Public link](https://public.tableau.com/views/GlobalOlympicSportsPerformanceAnalysis_17970729409170/OlympicPerformanceStory1992-2026?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) and use the **Season** and **Region** filters on the side to slice the charts. Use the tabs at the top to switch between the dashboards and the 3-point story.
