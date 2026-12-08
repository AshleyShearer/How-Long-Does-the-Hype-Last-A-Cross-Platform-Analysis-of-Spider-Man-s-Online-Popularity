## Data Dictionary

### TMDB Popularity Dataset

**File:** `all_spiderman_tmdb.csv`  
**Source:** TMDB Daily ID Exports  
**Records:** 267  
**Date Range:** September 3–November 30, 2026  

| Variable | Data Type | Description |
|---|---|---|
| `id` | Integer | Unique movie ID assigned by TMDB. |
| `original_title` | String | Original title of the movie. |
| `popularity` | Float | Daily TMDB popularity score. |
| `date` | Date | Date of the daily popularity observation. |

### Wikipedia Pageviews Dataset

**File:** `spiderman_wikipedia.csv`  
**Source:** Wikimedia Pageviews API  
**Records:** 455  

| Variable | Data Type | Description |
|---|---|---|
| `date` | Date | Date of the pageview observation. |
| `views` | Integer | Total daily English Wikipedia pageviews. |
| `article` | String | Wikipedia article title associated with each movie. |
| `release_date` | Date | Theatrical release date of the movie. |
| `days_since_release` | Integer | Number of days since the movie's theatrical release. |

### Combined Brand New Day Dataset

**File:** `brand_new_day_combined.csv`  
**Source:** TMDB and Wikimedia Pageviews API  
**Records:** 88  
**Date Range:** September 4–November 30, 2026  

| Variable | Data Type | Description |
|---|---|---|
| `id` | Integer | TMDB movie ID for Brand New Day. |
| `original_title` | String | Original movie title. |
| `popularity` | Float | Daily TMDB popularity score. |
| `date` | Date | Matching date between both datasets. |
| `views` | Integer | Daily Wikipedia pageviews. |
| `tmdb_normalized` | Float | TMDB popularity relative to its starting value of 100. |
| `wiki_normalized` | Float | Wikipedia pageviews relative to their starting value of 100. |

### Additional Variables

| Variable | Description |
|---|---|
| `week_since_release` | Number of completed weeks since theatrical release. |
| `starting_views` | Average daily Wikipedia pageviews during days 35–41 after release. |
| `retention` | Daily pageviews as a percentage of the first-week collection average. |
| `tmdb_weekly` | Weekly average TMDB popularity. |
| `weekly_views` | Weekly average daily Wikipedia pageviews. |
