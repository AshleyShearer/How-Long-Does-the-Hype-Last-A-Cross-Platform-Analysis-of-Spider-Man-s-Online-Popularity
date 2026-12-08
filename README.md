# Popularity-scores-for-Spider-Man-Brand-New-Day-compared-with-previous-Spider-Man-movies-on-TMDB
I’ll compare TMDB daily popularity scores for Spider-Man: Brand New Day against No Way Home and Far From Home over about 30 days in 2026, using TMDB’s public Daily ID Exports, requests, and pandas. I’ll chart the results with line and bar graphs to see how the newest film compares online.

# Spider-Man Popularity on TMDB: Brand New Day vs. No Way Home and Far From Home

Author: Ashley Shearer

## Summary

I compare TMDB daily popularity scores for Spider-Man: Brand New Day against No Way Home
and Far From Home over about 30 days in 2026, using TMDB's public Daily ID Exports, requests,
and pandas. I'll chart the results with line and bar graphs to see how the newest film
compares online.

## Data
**Source:** TMDB Daily ID Exports
(https://developer.themoviedb.org/docs/daily-id-exports), files named
`movie_ids_MM_DD_YYYY.json.gz`. This project uses TMDB data but is not
endorsed or certified by TMDB.
[If using Wikipedia: Wikimedia pageviews API, en.wikipedia, "user" traffic.]

**Collected:** November 15, 2026, covering exports from
October 16 to November 14, 2026. Requests used a User-Agent that identifies
me and a 3-second pause between downloads.

**Records:** 30 daily exports downloaded (none missing). After filtering to
the three movies by TMDB ID: 90 rows (30 per movie).

**In the repo:** `data/sample_clean.csv` (first 15 rows of the cleaned data)
and `data/DATA_DICTIONARY.md` (every field and what it means).

**Left out of the repo:** The raw `.json.gz` files (`data/raw/`). Each file
lists over a million movies, way more than used in this project. TMDB's
terms limit redistribution of its data. The full cleaned CSV is also left
out, the sample shows its structure. All files can be re-created by running
the notebook. No personal information was collected.

## Methods
Each daily export was downloaded with `requests`, saved locally, and
streamed line by line to keep only the three movies' TMDB IDs. The rows
were combined into one table (date, ID, title, popularity), checked for
missing values and duplicates, and compared using pandas and matplotlib.
A log scale is used in the line graph because Brand New Day's scores are
far higher than the other two.

## Findings


## How to reproduce
# How Long Does the Hype Last? An Analysis of Spider-Man’s Online Popularity

**Author:** Ashley Shearer  
**Course:** INFO 4617 – Web Data Science  
**University of Colorado Boulder | Fall 2026**

## Project Overview

This project analyzes how online audience interest changes after a movie's theatrical release by comparing three Spider-Man films:

- *Spider-Man: Far From Home* (2019)
- *Spider-Man: No Way Home* (2021)
- *Spider-Man: Brand New Day* (2026)

Inspired by my internship with Sony Pictures’ Digital Marketing team, this project uses publicly available web data to examine popularity trends, attention retention, and differences between digital platforms.

## Research Question

How does *Brand New Day* sustain online attention after release compared with previous Spider-Man movies, and do TMDB and Wikipedia show similar trends?

The intended audience is Sony Pictures’ Digital Marketing team. Understanding how audience interest changes over time could help inform the timing of promotional content and post-release marketing campaigns.

## Data Sources

### The Movie Database (TMDB)

- Source: [TMDB Daily ID Exports](https://developer.themoviedb.org/docs/daily-id-exports)
- Collection period: September 3–November 30, 2026
- Total records: 267
- Variables: Movie ID, original title, popularity score, and date

TMDB provides daily popularity scores that allow for comparisons between the three movies during the same calendar period.

### Wikimedia Pageviews API

- Source: [Wikimedia Pageviews API](https://wikimedia.org/api/rest_v1/)
- Total records: 455
- Variables: Article title, date, pageviews, release date, and days since release
- Traffic type: English Wikipedia user traffic across all access methods

Wikipedia provides historical pageview data, allowing the movies to be compared at equivalent stages after their theatrical releases. Collection begins 35 days after each movie's release, with a shared 90-day period used for direct comparisons.

The combined datasets contain **722 records**.

## Methods

The project was completed in Python using a Jupyter Notebook. The analysis includes:

- Automated data collection from public JSON exports and an API
- Data cleaning and organization using Pandas
- Checking for missing observations and duplicate records
- Aligning movie timelines by days since theatrical release
- Calculating daily and weekly popularity trends
- Comparing total, average, and peak Wikipedia pageviews
- Normalizing pageviews to measure attention retention
- Merging datasets by date
- Calculating Pearson correlation between TMDB and Wikipedia
- Creating visualizations using Matplotlib

## Setup and Installation

### Requirements

- Python 3
- Jupyter Notebook
- Requests
- Pandas
- Matplotlib

Install the required libraries by running the following command in your terminal:

```bash
pip install requests pandas matplotlib notebook
```

The `time` library is included with Python and does not require a separate installation.

### Running the Project

1. Download or clone this GitHub repository.
2. Open a terminal and navigate to the repository folder.
3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the Spider-Man analysis `.ipynb` file.
5. Update the identifying User-Agent with your own contact information if collecting new data.
6. Run the notebook cells in order to collect, clean, analyze, and visualize the data.

No API key is required for the data sources used in this project.

**Important:** TMDB daily exports are only available for a limited period. Historical collection cells may no longer run successfully once those files expire. Use the original saved CSV datasets, if included in the repository, to reproduce the analysis without downloading the historical exports again.

## Key Findings

| Movie | Average TMDB Popularity | Total Wikipedia Pageviews |
|---|---:|---:|
| Far From Home | 30 | 2.66 million |
| No Way Home | 60 | 5.22 million |
| Brand New Day | 637 | 3.78 million |

- Brand New Day dominated current TMDB popularity but ranked second in Wikipedia pageviews during the shared post-release comparison period.
- Brand New Day's TMDB popularity declined by approximately 70% throughout the collection period.
- Brand New Day dropped to around 25% of its starting Wikipedia attention between days 85 and 115 after release.
- TMDB and Wikipedia had a modest positive correlation of approximately 0.33.
- An unexpected TMDB popularity spike on October 20 was not reflected on Wikipedia.

These findings demonstrate that generating attention and maintaining attention are two different things. They also suggest that relying on a single platform may provide an incomplete understanding of audience interest.

## Ethical Considerations

This project uses publicly available, aggregated data and does not collect personal or identifiable user information.

An identifying User-Agent and two-second pauses during TMDB collection were used to support responsible web data collection.

Spidey Tracker was originally considered as a potential data source but was excluded due to Sony Pictures’ website terms of use.

## Limitations

- Historical TMDB exports were unavailable for equivalent post-release comparisons.
- Brand New Day had a shorter available Wikipedia collection period than the older films.
- The analysis does not include the first 35 days following theatrical release.
- Popularity scores and pageviews do not directly measure ticket sales, movie viewership, or audience opinions.
- The data cannot establish what caused individual popularity spikes or declines.
- Wikipedia data is limited to English-language articles.

## Conclusion

Although Brand New Day received significantly higher current TMDB popularity, No Way Home received more Wikipedia attention at equivalent stages after release. Both platforms showed an overall decline in Brand New Day's popularity, but their individual trends did not consistently align.

For entertainment marketing teams, monitoring multiple digital platforms over time could provide a more comprehensive understanding of audience interest and help identify opportunities for further promotional engagement.

## References

- [The Movie Database – Daily ID Exports](https://developer.themoviedb.org/docs/daily-id-exports)
- [Wikimedia Pageviews API](https://wikimedia.org/api/rest_v1/)
- [Web Data Science – Brian Keegan](https://cuinfoscience.github.io/Web-Data-Science-Book/)
- [Sony Pictures – Terms of Use](https://www.sonypictures.com/corp/tos.html)
