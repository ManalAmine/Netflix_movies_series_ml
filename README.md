# Netflix Movies and Series Analysis

An exploratory data analysis of Victor Soeiro's 2022 snapshot of the US Netflix catalogue. The project compares movies and series, examines genres and countries, studies release-year trends, ranks titles, and tests relationships between audience ratings and popularity.

## Repository contents

- `Netflix_Project.ipynb` — complete analysis, visualizations, statistical tests, findings, and conclusions
- `titles.csv` — title-level catalogue data
- `credits.csv` — actor and director credits linked to the titles dataset
- `requirements.txt` — Python packages needed to run the notebook

## Run the project

1. Clone this repository.
2. Create and activate a Python environment.
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter and open `Netflix_Project.ipynb`:

   ```bash
   jupyter notebook
   ```

Keep the two CSV files in the same directory as the notebook.

## Dataset

Source: [Netflix TV Shows and Movies by Victor Soeiro](https://www.kaggle.com/datasets/victorsoeiro/netflix-tv-shows-and-movies)

The data is a 2022 snapshot of the US Netflix catalogue, not a live or global catalogue. IMDb votes and TMDB popularity are used as demand proxies because title-level viewing and sales data are unavailable.

