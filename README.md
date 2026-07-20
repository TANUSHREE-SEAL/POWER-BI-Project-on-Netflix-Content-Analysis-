<img width="1327" height="694" alt="Screenshot 2026-07-19 113237" src="https://github.com/user-attachments/assets/20795c76-9f32-4c66-b14b-8132a3f1b796" />
# POWER-BI-Project-on-Netflix-Content-Analysis-
# 🎬 Netflix Content Analytics Dashboard

An interactive Power BI dashboard analyzing Netflix's global content catalog — covering 9,000+ titles released between 1925 and 2021 — to uncover trends in content type, ratings, growth, geography, and talent.

## 📌 Overview

This project explores Netflix's content library to answer key business questions:

- What does the current catalog composition look like?
- How has content production grown over time?
- Which content ratings dominate the platform?
- Where in the world is Netflix content produced?
- Who are the top contributing directors and actors?

The final deliverable is a **3-page interactive Power BI report** designed to move from high-level KPIs to granular, filterable detail.

---

## 🖥️ Dashboard Pages

### 1. Executive Overview
High-level KPIs and catalog snapshot.
- Total titles, movies, and TV shows
- Catalog composition (Movies vs. TV Shows)
- Titles by content rating (TV-MA, TV-14, PG-13, etc.)
- TV show growth by release year
- Filters: Type, Release Year (range slider)

### 2. Content Profile & Genre
Deep dive into genre and content classification trends across the catalog.

### 3. Geographical & Talent
Global and talent-focused view.
- World map visualizing content distribution by country
- Director and country filters
- Total directors and total unique actors
- Searchable title table (title, director, release year, description)

---

## 📊 Key Insights

| Metric | Value |
|---|---|
| Total Titles | 9,000 |
| Total Movies | 6,000 (69.6%) |
| Total TV Shows | 3,000 (30.4%) |
| Total Directors | 5,000 |
| Total Unique Actors | 36,000 |
| Peak TV Show Release Year | 2020 (436 titles) |
| Top Rating | TV-MA (3,200 titles) |
| Data Range | 1925 – 2021 |

**Highlights:**
- The catalog is heavily weighted toward mature/teen audiences, with **TV-MA** and **TV-14** accounting for the majority of titles.
- TV show production stayed flat for decades before **exploding post-2015**, reflecting Netflix's aggressive original-content strategy.
- Content spans a wide global footprint, with concentrated production hubs in North America, Europe, and Asia.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — data modeling, DAX measures, and interactive report design
- **Power Query** — data cleaning and transformation
- **DAX** — custom measures for KPIs (total titles, composition %, rating breakdowns)
- **Bing Maps visual** — geographical content distribution
- **CSV / Excel** — raw dataset source and handling

---

## 📁 Project Structure

```
netflix-content-dashboard/
│
├── data/
│   └── netflix_titles.csv        # Raw dataset
│
├── dashboard/
│   └── netflix_dashboard.pbix    # Power BI report file
│
├── screenshots/
│   ├── executive_overview.png
│   ├── content_profile.png
│   └── geographical_talent.png
│
└── README.md
```
---

## 📷 Preview

<img width="1327" height="694" alt="Screenshot 2026-07-19 113237" src="https://github.com/user-attachments/assets/719ea934-f4ad-41d0-8116-a3d4034eacb7" />
<img width="1326" height="747" alt="Screenshot 2026-07-19 113259" src="https://github.com/user-attachments/assets/37169768-1d0b-478a-972b-37c479bab87d" />
<img width="1327" height="750" alt="Screenshot 2026-07-19 113345" src="https://github.com/user-attachments/assets/f963b3ec-e88c-4471-aee6-e4a4027699bf" />
<img width="1327" height="747" alt="Screenshot 2026-07-19 113409" src="https://github.com/user-attachments/assets/b8cda5c2-98db-4311-8899-6abfab769b8f" />
<img width="1327" height="747" alt="Screenshot 2026-07-19 113409" src="https://github.com/user-attachments/assets/5577d543-a428-494b-8b86-066493619ac2" />
<img width="1327" height="747" alt="Screenshot 2026-07-19 113409" src="https://github.com/user-attachments/assets/985b0d4b-3847-4c0d-8725-c3ca3e15df88" />
<img width="1329" height="749" alt="Screenshot 2026-07-19 113457" src="https://github.com/user-attachments/assets/85853414-9bf0-4053-9aa0-476204e0e6ba" />

---

## 📈 Future Improvements

- Add genre-level trend analysis with time filters
- Incorporate viewership/engagement data (if available)
- Build a DAX-driven "content recommendation" style KPI page
- Publish to Power BI Service with scheduled data refresh

---

## 📄 Data Source

Dataset based on publicly available Netflix titles data (title, director, cast, country, release year, rating, description, etc.).
From Kaggle
---

## 📬 Contact

If you have questions or feedback about this project, feel free to reach out or connect with me on https://www.linkedin.com/in/tanushree-seal-988970394/

---

⭐ If you found this project useful, consider giving it a star!
