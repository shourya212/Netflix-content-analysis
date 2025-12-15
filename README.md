
# 🎬 Netflix Content Strategy: A Deep Dive Analysis  
*A Data Analytics Portfolio Project*

## 📌 Project Overview
This project presents a comprehensive analysis of Netflix’s content library to **reverse-engineer its content investment strategy**.  
By analyzing trends in content type, genre, geography, and the rise of Netflix Originals, this project answers a core business question:

> **How does Netflix decide what content to invest in?**

The project covers the **entire analytics lifecycle** — from data cleaning and exploratory analysis in Python to building a **final interactive dashboard in Power BI**.

---

## 🛠️ Tech Stack
**Python** – Data cleaning, processing, and exploratory data analysis  
**Libraries** – Pandas, NumPy, Matplotlib, Seaborn, Plotly  
**Power BI** – Interactive business intelligence dashboard  
**Jupyter Notebook** – Analysis and experimentation environment  

---

## 📊 Data Source
**Dataset:** Netflix Movies and TV Shows  
**Source:** Kaggle  
**Description:**  
A public dataset containing metadata of all movies and TV shows available on Netflix as of 2022, including:
- Content type (Movie / TV Show)
- Title, Director, Cast
- Country of production
- Release year & date added to Netflix
- Rating, duration, and genre

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning & Preparation (Python)
The raw dataset required extensive preprocessing before analysis.

**Key Steps:**
- **Handling Missing Values**
  - Filled missing `director`, `cast`, and `country` with `"Unknown"`
  - Dropped rows with missing `date_added` or `rating`
- **Data Type Correction**
  - Converted `date_added` to datetime format
- **Feature Engineering**
  - Extracted `year_added` and `month_added` for time-series analysis
  - Created a proxy column `content_source`:
    - Classified a title as **Netflix Original** if `release_year == year_added`
  - Split and exploded `country` and `listed_in` columns for accurate multi-country and multi-genre analysis
- **Final Output**
  - Generated a cleaned dataset:  
    `data/netflix_dashboard_data.csv`  
    (Used as the single source of truth for visualization)

---

### 2️⃣ Exploratory Data Analysis (EDA)
Using the cleaned dataset, exploratory analysis was conducted to uncover trends and validate hypotheses.

**Key Findings:**
- A clear **shift from Movies to TV Shows** starting around 2018
- Strong dominance of **TV-MA and TV-14** rated content
- Identification of major international production hubs:
  - India, UK, Japan, South Korea, Spain

---

### 3️⃣ Dashboard Creation (Power BI)
Insights from EDA were translated into a **3-page interactive Power BI dashboard**.

**Dashboard Pages:**
1. **Overview**
   - Total titles KPI
   - Movies vs TV Shows breakdown
   - Top genres
   - Timeline of content additions
2. **Originals vs Licensed**
   - Genre, rating, and country comparison
   - Strategic differences in content investment
3. **Global Footprint**
   - Geospatial visualization of production hotspots
   - Growth of international content

---

## 📈 Key Insights & Business Recommendations

### 🚀 Insight 1: Strategic Pivot to TV Shows & Originals
Netflix has shifted from a licensed movie library to a **producer of binge-worthy original TV series**.  
Around 2018, TV shows began to surpass movies in new content additions.

**Business Implication:**
- Episodic content drives **subscriber retention**
- A high number of single-season shows supports a **fail-fast experimentation model**
- Successful concepts are scaled; underperformers are quickly discontinued

---

### 🌎 Insight 2: Aggressive Globalization with Local Production
While the US remains dominant, Netflix has rapidly expanded original production in:
- South Korea
- India
- Spain
- Japan
- UK

These are not just licensed titles — they are **regionally produced Originals** with global reach.

**Business Recommendation:**
- Continue investing in regional production hubs
- Use data-driven localization:
  - Thrillers in Spain
  - Dramas in South Korea
- Proven success examples: *Money Heist*, *Squid Game*

---

### 🎯 Insight 3: Focus on the Adult Binge-Watcher
Netflix Originals heavily target **TV-MA and TV-14** audiences.  
Dominant genres include **Drama** and **Thriller**, optimized for binge consumption.

**Business Recommendation:**
- Adult content strategy is strong
- Opportunity gap exists in **family-friendly and children’s Originals**
- Expanding this segment could unlock long-term family subscriptions

---



<img width="1436" height="806" alt="image" src="https://github.com/user-attachments/assets/b6ee4d72-64a9-4cf8-b38d-390e538c14c8" />
