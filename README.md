# 🎬 Netflix Movies & TV Shows SQL Analysis

![SQL](https://img.shields.io/badge/SQL-MySQL-blue?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Beginner-success?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-orange?style=for-the-badge)

## 📌 Project Overview

This project explores the **Netflix Movies & TV Shows** dataset using SQL.

The objective of this project is to practice SQL by solving real-world business questions related to Netflix's content library. The analysis includes filtering, aggregation, grouping, sorting, and date-based operations to derive meaningful insights from the dataset.

This project helped me strengthen my understanding of SQL fundamentals through hands-on practice.

---

## 🛠️ Tools & Technologies

- MySQL Workbench
- SQL
- Kaggle Dataset
- GitHub

---

## 📂 Dataset

**Dataset Name:** Netflix Movies and TV Shows

The dataset contains information about Netflix content including:

- Show ID
- Type (Movie / TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

---

# 📊 SQL Queries & Analysis

---

## 1️⃣ Count Movies vs TV Shows

### 🎯 Problem Statement

Find the total number of Movies and TV Shows available on Netflix.

### 💻 SQL Query

```sql
SELECT type,
COUNT(*) AS Total_Content
FROM netflix_titles
GROUP BY type;
```

### 📷 Output

<img width="327" height="287" alt="image" src="https://github.com/user-attachments/assets/38ae5937-cac4-4ba2-a143-ec7032075711" />


### 💡 Insight

Netflix contains significantly more **Movies** than **TV Shows**, indicating a stronger focus on movie content.

---

## 2️⃣ Top 10 Countries Producing Netflix Content

### 🎯 Problem Statement

Identify the countries with the highest number of Netflix titles.

### 💻 SQL Query

```sql
SELECT country,
COUNT(*) AS Total_Content
FROM netflix_titles
WHERE country IS NOT NULL
GROUP BY country
ORDER BY Total_Content DESC
LIMIT 10;
```

### 📷 Output

<img width="552" height="337" alt="image" src="https://github.com/user-attachments/assets/648d81f0-a9ad-4b81-8e7b-0aaf7479d203" />


### 💡 Insight

The **United States** contributes the highest number of titles, followed by other major content-producing countries.

---

## 3️⃣ Top 10 Directors with Most Titles

### 🎯 Problem Statement

Find the directors who have directed the most Netflix titles.

### 💻 SQL Query

```sql
SELECT director,
COUNT(*) AS Total_Titles
FROM netflix_titles
WHERE director IS NOT NULL
GROUP BY director
ORDER BY Total_Titles DESC
LIMIT 10;
```

### 📷 Output
<img width="420" height="355" alt="image" src="https://github.com/user-attachments/assets/e017ab22-968e-48b4-8cf6-4b2d4334bc60" />



### 💡 Insight

A small number of directors have contributed multiple titles, while many directors appear only once.

---

## 4️⃣ Content Released Each Year

### 🎯 Problem Statement

Analyze how Netflix content is distributed across release years.

### 💻 SQL Query

```sql
SELECT release_year,
COUNT(*) AS Total_Content
FROM netflix_titles
GROUP BY release_year
ORDER BY release_year;
```

### 📷 Output

<img width="382" height="626" alt="image" src="https://github.com/user-attachments/assets/fd3729d8-0227-4a1f-8e95-500e6a60fbeb" />


### 💡 Insight

The dataset shows a noticeable increase in content production in recent years before stabilizing.

---

## 5️⃣ Most Common Content Ratings

### 🎯 Problem Statement

Find the most frequently occurring content ratings.

### 💻 SQL Query

```sql
SELECT rating,
COUNT(*) AS Total_Content
FROM netflix_titles
WHERE rating IS NOT NULL
GROUP BY rating
ORDER BY Total_Content DESC;
```

### 📷 Output
<img width="262" height="290" alt="image" src="https://github.com/user-attachments/assets/e271565d-d6a5-4f2e-8822-4ff1c0133f20" />


### 💡 Insight

Certain ratings like TV-MA , TV-14 etc dominate the platform, reflecting the target audience for Netflix content.

---

## 6️⃣ Top 10 Most Common Genres

### 🎯 Problem Statement

Identify the most common genres available on Netflix.

### 💻 SQL Query

```sql
SELECT listed_in,
COUNT(*) AS Total_Content
FROM netflix_titles
GROUP BY listed_in
ORDER BY Total_Content DESC
LIMIT 10;
```

### 📷 Output

<img width="527" height="287" alt="image" src="https://github.com/user-attachments/assets/2ec050b2-1e30-44b2-97c0-59bccfb2efe2" />


### 💡 Insight

Drama, International content, and Comedy-related genres appear frequently in the dataset.

---

## 7️⃣ Movies Released After 2020

### 🎯 Problem Statement

Retrieve all movies released after the year 2020.

### 💻 SQL Query

```sql
SELECT title,
release_year
FROM netflix_titles
WHERE type='Movie'
AND release_year > 2020;
```

### 📷 Output

<img width="492" height="537" alt="image" src="https://github.com/user-attachments/assets/bd75de05-ed50-4135-8f13-982d3b3b2581" />


### 💡 Insight

Netflix continues expanding its movie catalog with newly released titles every year.

---

## 8️⃣ TV Shows with More Than One Season

### 🎯 Problem Statement

Find TV Shows that have more than one season.

### 💻 SQL Query

```sql
SELECT title,
duration
FROM netflix_titles
WHERE type='TV Show'
AND duration NOT LIKE '1 Season';
```

### 📷 Output

<img width="372" height="472" alt="image" src="https://github.com/user-attachments/assets/5470160b-196a-48a2-ade9-eb865d7edf2f" />


### 💡 Insight

Many TV Shows on Netflix have multiple seasons, indicating continued audience engagement.

---

## 9️⃣ Top 10 longest movies on netflix

### 🎯 Problem Statement

Analyze the longest movies available on Netflix .

### 💻 SQL Query

```sql
SELECT title,
       duration
FROM netflix_titles
WHERE type = 'Movie'
ORDER BY CAST(REPLACE(duration, ' min', '') AS UNSIGNED) DESC
LIMIT 10;
```

### 📷 Output

<img width="336" height="276" alt="image" src="https://github.com/user-attachments/assets/bb4ddeb5-0aa4-47a0-ab24-a7fcb7561c48" />


### 💡 Insight

Netflix includes movies with a wide range of durations. This query identifies the longest movies available in the dataset.

---
## 🔟 Latest Movies Available on Netflix

### 🎯 Problem Statement

Retrieve the 10 most recently released movies available in the Netflix dataset.

### 💻 SQL Query

```sql
SELECT title,
       release_year
FROM netflix_titles
WHERE type = 'Movie'
ORDER BY release_year DESC
LIMIT 10;
```

### 📷 Output

<img width="465" height="290" alt="image" src="https://github.com/user-attachments/assets/c4150e21-4810-4268-b4b4-a38b686fa754" />


### 💡 Insight

This query highlights the most recently released movies in the dataset. It demonstrates how SQL can be used to sort data and retrieve the latest records using `ORDER BY` and `LIMIT`.




# 🎯 SQL Concepts Practiced

- ✅ SELECT
- ✅ WHERE
- ✅ GROUP BY
- ✅ ORDER BY
- ✅ COUNT()
- ✅ Aggregate Functions
- ✅ LIMIT
- ✅ LIKE
- ✅ Date Functions
- ✅ Filtering NULL Values

---

# 📈 Key Learnings

Through this project, I improved my understanding of:

- Writing SQL queries for real-world datasets
- Data filtering and sorting
- Aggregate functions
- Grouping data for analysis
- Working with date functions
- Extracting meaningful insights from raw data

---

# 🚀 Future Improvements

Some enhancements I plan to add in future versions include:

- Advanced SQL queries using CASE statements
- Window Functions
- Common Table Expressions (CTEs)
- Stored Procedures
- Views
- Data Visualization using Power BI/Tableau

---

# 👩‍💻 About Me

I'm currently learning **Data Analytics** and building projects to strengthen my skills in SQL, Excel, Power BI, and Python.

Thank you for visiting this repository! ⭐
