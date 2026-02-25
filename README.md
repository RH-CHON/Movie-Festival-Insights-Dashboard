# Movie-Festival-Insights-Dashboard

> **Note:** This full-stack application was originally developed as a core component of my BSc Database and Information Management Systems module. The documentation below has been updated for portfolio presentation to highlight the data engineering pipeline and strategic business outcomes.

## Summary
This project provides a data-driven web application designed to optimise operational decision-making for movie festival organisers. By extracting and analysing historical sentiment data (over 1 million records), the platform allows non-technical stakeholders to easily query movie popularity metrics to make informed scheduling and acquisition decisions.

## Tech Stack
* **Data Engineering / ETL:** Python, MySQL, Excel Power Query
* **Infrastructure:** Docker, Docker Compose
* **Frontend & Visualisation:** JavaScript, HTML/CSS
* **Analysis:** SQL, scikit-learn

## Strategic Insights Generated
* Identified that while the Drama genre contains the highest volume of total movies, the IMAX format drives the highest average box office revenue per genre, indicating a discrepancy between supply and profitability.
* Isolated a distinct audience overlap, identifying that 20.2% of viewers assign high ratings to both the Children and Drama categories, allowing organisers to schedule contiguous screening blocks for this dual-target demographic.

## Platform Features & UI
1. **Interactive Data Discovery**

The core dashboard allows users to query the database using complex, multi-variable filters (release year, runtime, and thematic tags). Individual movie records dynamically pull relational data, including directors, stars, and runtimes.

![Interactive Dashboard UI](screenshot/dashboard.png)
![Movie Details View](screenshot/movie-details.png)

2. **Market Intelligence**

The platform aggregates macro-level trends into automated bar charts detailing total movies per genre, average box office revenue, and a polarisation metric. Users can drill down to view granular star-rating distributions per genre.

![Macro Popularity Reporting](screenshot/popularity-report-2.png)
![Granular Rating Distribution](screenshot/rating-distribution-by-genre-2.png)

3. **Audience Segmentation & Behavioral Profiling**

A 2x2 matrix tool enables cross-genre audience segmentation to identify overlapping cohorts. The system also maps user personality traits (Conscientiousness, Openness, Extraversion) to preferred genres via radar charts and tracks individual viewer rating histories.

![Cross-Genre Audience Matrix](screenshot/analysis-rating-analysis-2.png)
![Psychological Trait Radar Chart](screenshot/viewer-personality.png)
![Individual Viewer Tracking Plot](screenshot/viewer-rating-history-2.png)

4. **Predictive Analytics & Custom Scheduling**

A predictive engine forecasts anticipated user ratings for unreleased movies based on genre and user tags. Users can create custom scheduling lists for event planning.

![Predictive Rating Engine](screenshot/predict-ratings.png)
![Custom List](screenshot/my-list.png)

## Data Architecture
![ERD](backend/database/ERD-v2-Normalised.png)

## Data Cleaning Processes
Prior to loading the data into the MySQL database, the raw CSVs underwent rigorous cleaning using Excel. Key steps included:
* Temporal Standardisation: Converted raw UNIX epoch timestamps across all datasets into standardised `yyyy-mm-dd hh:mm:ss` formats.
* Schema Normalisation: Deconstructed flat, delimited genre strings into relational mapping tables and resolved outdated external referential IDs to ensure valid SQL joins.
* (Detailed process can be found [here](backend/database/dataCleaning.md))

## Technical Implementation & Deployment 
1. Create a file named `.env` in the root directory.

Example:
```
MYSQL_ROOT_PASSWORD=root1234
MYSQL_DATABASE=movie_festival
MYSQL_USER=app_user
MYSQL_PASSWORD=user_password
```

2. 
Method 1. Download `initdb.sql` from [here](https://liveuclac-my.sharepoint.com/:u:/g/personal/zcakcwh_ucl_ac_uk/EWgurqlDUdRCnipgBaUsfkoBdgrqb2WtI-Kyc0lLw1RI6A?e=ZwYCY8) and place it in `scripts/` (recommanded)

Method 2. Download all [12 csv](https://liveuclac-my.sharepoint.com/:f:/g/personal/zcakcwh_ucl_ac_uk/El9AhVE4phRAmTJWq1BqPP0BV7RxJAE6Htl-0hgxmZGTSw?e=U3PpId) and replace the files in `backend/database/cleaned/`. Then run the following to generate `initdb.sql`:
```
python3 scripts/CSV_to_INSERT.py
```

3. Build and start the container:
```
docker-compose up -d
```

Depending on your hardware, it might take up to 20 minutes to initialise the database, as there are over 1 million SQL `INSERT` statements in `initdb.sql` to populate the entire database.

After finish, webpage can be accessed through http://localhost:5173/.

## Data Validation
You should expect the following number of records for each of the entity if the setup is correct:
```
mysql> SELECT 'directors' AS table_name, COUNT(*) AS `rows` FROM directors
    -> UNION ALL SELECT 'genres', COUNT(*) FROM genres
    -> UNION ALL SELECT 'list_movies', COUNT(*) FROM list_movies
    -> UNION ALL SELECT 'lists', COUNT(*) FROM lists
    -> UNION ALL SELECT 'movie_genres', COUNT(*) FROM movie_genres
    -> UNION ALL SELECT 'movie_stars', COUNT(*) FROM movie_stars
    -> UNION ALL SELECT 'movie_tags', COUNT(*) FROM movie_tags
    -> UNION ALL SELECT 'movies', COUNT(*) FROM movies
    -> UNION ALL SELECT 'personality_rating', COUNT(*) FROM personality_rating
    -> UNION ALL SELECT 'planner_user', COUNT(*) FROM planner_user
    -> UNION ALL SELECT 'ratings', COUNT(*) FROM ratings
    -> UNION ALL SELECT 'stars', COUNT(*) FROM stars
    -> UNION ALL SELECT 'tags', COUNT(*) FROM tags
    -> UNION ALL SELECT 'user_personality', COUNT(*) FROM user_personality
    -> UNION ALL SELECT 'users', COUNT(*) FROM users
    -> ORDER BY table_name;

+--------------------+--------+
| table_name         | rows   |
+--------------------+--------+
| directors          |   4027 |
| genres             |     20 |
| lists              |      0 |
| list_movies        |      0 |
| movies             |   9742 |
| movie_genres       |  22084 |
| movie_stars        |  38968 |
| movie_tags         |   3683 |
| personality_rating | 920264 |
| planner_user       |      0 |
| ratings            | 100836 |
| stars              |  15670 |
| tags               |   1475 |
| users              |    610 |
| user_personality   |   1820 |
+--------------------+--------+
15 rows in set (0.42 sec)
```

```
mysql> SELECT * FROM personality_rating LIMIT 5;

+----------+----------------------------------+---------+--------+---------------------+
| ratingId | useri                            | movieId | rating | timestamp           |
+----------+----------------------------------+---------+--------+---------------------+
|        1 | 8e7cebf9a234c064b75016249f2ac65e |       1 |      5 | 2001-09-10 17:19:56 |
|        2 | b7e8a92987a530cc368719a0e60e26a3 |       1 |    3.5 | 2017-03-16 14:30:31 |
|        3 | 92561f21446e017dd6b68b94b23ad5b7 |       1 |      2 | 2005-10-26 03:27:00 |
|        4 | 8e7cebf9a234c064b75016249f2ac65e |       2 |      4 | 2001-09-28 11:34:55 |
|        5 | 77c7d756a093150d4377720abeaeef76 |       2 |    2.5 | 2015-02-17 11:45:06 |
+----------+----------------------------------+---------+--------+---------------------+
5 rows in set (0.00 sec)
```