# How-Long-Does-the-Hype-Last-A-Cross-Platform-Analysis-of-Spider-Man-s-Online-Popularity

Author: Ashley Shearer

## Summary

Analysis of how online attention changes after the theater release dates of Spider-Man: Brand New Day, No Way Home, and Far From Home. Using Python, TMDB popularity scores, and Wikipedia pageviews, the analysis explores popularity trends, attention retention, and cross-platform correlation. Inspired by my internship with Sony Pictures’ Digital Marketing team, this project demonstrates how publicly available web data can help inform post-release marketing strategies.

- *Spider-Man: Far From Home* (2019)
- *Spider-Man: No Way Home* (2021)
- *Spider-Man: Brand New Day* (2026)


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
