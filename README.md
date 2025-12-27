# Netflix Catalog Analysis — Power BI Dashboard

## Project Overview
This project provides an exploratory and analytical overview of the Netflix catalog using Power BI.
The objective is to analyze the platform’s content strategy through multiple dimensions: time, geography, genres, formats, and key contributors.

---

## Language Note
The Power BI dashboard is primarily presented in **English** for analytical and visualization purposes.
The final **Conclusion & Key Insights** slide is intentionally written in **French**, illustrating the ability to communicate insights in a bilingual context.

---

## Dataset
- Source: Netflix titles dataset
- Main fields:
  - Title, Type (Movie / TV Show)
  - Country
  - Date Added, Release Year
  - Genre (listed_in)
  - Rating
  - Duration / Seasons
  - Cast & Director

---

## Data Preparation
- Data cleaning and transformation performed in Power Query
- Split of multi-valued fields (countries, genres, cast, directors)
- Creation of a star schema:
  - FACT_TITLES
  - DIM_COUNTRY
  - DIM_GENRE
  - DIM_CAST
  - DIM_DIRECTOR
  - DIM_DATE
- Dedicated DAX measures for each analytical axis

---

## Dashboard Structure

### Overview
- Total titles, movies, TV shows
- Growth of the catalog over time
- Top genres and countries

### Movies vs TV Shows
- Content distribution
- Movie duration analysis
- TV shows seasons distribution
- Rating comparison

### Geographical Analysis
- Global distribution of Netflix content
- Top producing countries
- Evolution of international content

### Genres & Ratings
- Dominant genres
- Genre distribution by content type
- Content maturity analysis

### People (Actors & Directors)
- Most frequent actors and directors
- Recurrent collaborations
- Insights on Netflix partnerships

### Conclusion & Key Insights
- Summary of strategic findings
- Netflix content positioning and trends

---

## Key Insights
- Netflix’s catalog is dominated by movies, with strong growth in TV shows since 2016.
- The United States, India, and the United Kingdom are the main contributors.
- Drama and Comedy are the most represented genres.
- A large share of content is rated TV-MA, highlighting a mature content strategy.
- Netflix relies on recurring collaborations with selected actors and directors.

---

## Tools & Technologies
- Power BI Desktop
- Power Query
- DAX
- Data modeling (Star Schema)

---

## Purpose
This project was developed as a **portfolio project** to demonstrate skills in:
- Data cleaning and modeling
- Business-oriented data analysis
- Interactive dashboard design
- Data storytelling

---

## Author
Gwaldys Otounga  
Data & AI Analyst
