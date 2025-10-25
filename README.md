# 🌍 Global Malaria Data Analysis & Dashboard

## Background
Malaria has been a persistent public health challenge in Nigeria for as long as I can remember. Growing up, malaria was always part of the conversation in schools, homes, and hospitals. Every person I know has experienced it at some point.

This inspired me to explore malaria data beyond Nigeria to understand how the world has been tackling it, where we’ve made progress, and where challenges remain.

The dataset I used comes from the **Global Health Observatory** and **World Health Organization (WHO)** malaria indicators, covering 2000–2023 for various regions.

---

## Project Objective
To analyze and visualize malaria incidence and deaths across countries and regions, uncovering global and regional trends while communicating insights clearly for public health awareness and decision making.

---

## Tools Used
- **Python** – Data cleaning, preprocessing, and exploratory analysis  
- **Pandas & Matplotlib** – Data wrangling and visualization  
- **Power BI** – Interactive dashboard creation with DAX measures

---

## 📊 Data Overview
**Columns include:**
- `Country`
- `Year`
- `Incidence_per_1000`
- `Malaria_Deaths`
- `Region`

> Note: WHO data excludes most European countries as they have reported *zero or no significant malaria transmission for decades*, hence the analysis focuses on **Africa, Asia, and parts of America**.

---

## Methodology
1. **Data Cleaning & Preparation (Python)**
   - Handled missing data and standardized country names/codes.
   - Derived regional groupings for visualization.
   - Conducted exploratory data analysis (EDA) to understand patterns.
2. **Visualization & Dashboarding (Power BI)**
   - Built KPIs:
     - Total Deaths
     - Average Incidence per 1,000
     - % Change in Deaths
     - % Change in Incidence
   - Designed visuals:
     - Filled Map for regional spread  
     - Line chart for trends over time  
     - Bar chart for Top 10 countries by incidence  

---

## Key Insights
- Africa remains the most affected region, accounting for the majority of global malaria deaths.  
- Asia shows consistent improvement, with steady declines in both incidence and mortality.  
- Certain countries have achieved near elimination, proving targeted interventions work.  
- Malaria remains largely endemic in tropical and subtropical regions where climate and access to healthcare intersect.
- Nigeria, Africa’s largest economy and most populous nation, remains one of the countries most affected by malaria.
- Average incidence in Nigeria:For every 1,000 people, around 341 are affected by malaria.  
- Nigeria had a noticeable decline from 2006 to 2015, a temporary spike around 2020 likely linked to COVID related disruptions, followed by a gradual decline.
- Although the malaria burden in Nigeria is decreasing, the country still contributes the largest share of global malaria deaths, driven by weak healthcare systems, population density, and environmental conditions.

---

## 💬 Reflection
Working on this project reinforced how **data and healthcare** are deeply connected.  
It’s not just about analyzing trends, it’s about understanding whythey exist, and how insights can help stakeholders design better policies, improve accessibility, and ultimately save lives.

---

## 🔗 Repository Contents
- `malaria_eda.ipynb` → Python notebook for data cleaning & exploration  
- `malaria_dashboard.pbix` → Power BI interactive dashboard  
- `data/malaria_with_regions.csv` → Cleaned dataset  
- `README.md` → Project documentation

---

## Future Work
- Incorporate newer malaria datasets when it's updated by WHO(post-2023)  
- Use machine learning to forecast malaria incidence trends  
- Integrate environmental data (temperature, rainfall) to explore correlations

---

## 🩺 Author
**Emmanuella Osuala**  
Data Analyst  
[GitHub](https://github.com/brownskinnedella/) | [LinkedIn](https://www.linkedin.com/in/emmanuella-osuala-839394197/)
