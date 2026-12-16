# Video Game Ratings Analysis
A small pandas and NumPy project that explores user ratings for 18,800 video game releases from 1995 to 2021.

## Questions
1. What was the best rated game in 2006?
2. How many games were released each year?
3. What is the best rated game for each console?
4. What is the average rating for each console?
5. How did the average rating change over time?

## Key findings
- **Best game of 2006:** The best game was a four-way tie at 9.1 between Okami, God Hand, Metal Gear Solid 3: Subsistence, and Devil May Cry 3: Special Edition, all on PlayStation 2.
- **Busiest year:** 2018 with 767 different game releases.
- **Highest average by console:** Nintendo 64, at 7.95.
- **Ratings over time:** The average fell from 7.59 in 2000 to 6.77 in 2021.
- **Typical rating:** The median of this data set is 7.3 and 36% of rated releases score from 7.0 to 7.9.

![Average rating by year](average_rating_by_year.png)

*Average user rating by release year. The vertical axis runs from 6 to 8, so the drop looks steeper than it would on a full 0 to 10 scale.*

## How to run
1. Install the libraries: 
    ```
    pip install -r requirements.txt
    ```
2. Put the dataset in this folder and name it video_games.csv.
3. Run the script:
    ```
    python video_games_analysis.py
    ```

## Data Cleaning
- One duplicate row was removed.
- Console names were stripped of extra spaces.
- Release dates were converted from text to dates.
- "tbd" ratings were treated as missing.

## Tools used
- Python
- Pandas
- NumPy
- Matplotlib

## Limitations
- This dataset has no vote count, so some top ratings may be relying on a few votes.
- A game released on multiple consoles has one row per different console.
- Years before 2000 have few rated games, so the line chart starts at 2000.
- The year 2021 only goes up to October 15.

## Data Source
## Data Source
[Video Games Data](https://www.kaggle.com/datasets/maso0dahmed/video-games-data) on Kaggle, by maso0dahmed, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).