# Video Game Sales Data Analysis and Preprocessing

An exploratory data preparation project on the video game industry in the early 21st century.

## Data
`new_games.csv`: (16,956 records, 11 columns). It contains game titles, platforms, release years, genres, regional sales, review scores and ESRB ratings. The raw dataset is not included.

## Approach
- Data quality assessment and column/type normalization
- Missing value analysis and treatment, duplicate removal
- Filtering to 2000–2013 and review score categorization
- Platform representation analysis

## Results
- 16,444 records retained after preprocessing (512 removed, 3.02%).
- 12,781 records in the analytical subset.
- PS2 and Nintendo DS lead by record count (2,127 and 2,120 respectively).
- The seven leading platforms account for 9,721 records (approximately 76%).

## Running the notebook
Install dependencies with `pip install -r requirements.txt` and open `video_game_sales_analysis.ipynb` in Jupyter. Authorized access to the original data is required for reproduction.
