# 🎧 Spotify Music Trends Analysis

## Overview

This project explores an open Spotify tracks dataset to understand how track popularity and audio features (danceability, energy, valence and more) are distributed across genres, using Python and Pandas.

## Objectives

- Find which genres and artists have the most tracks
- Study the distribution of track popularity
- Compare danceability, energy, valence and acousticness across genres
- Check whether track duration is associated with popularity
- Identify correlated audio features
- Compare popular and less popular tracks

## Dataset

- **Source:** Spotify Tracks Dataset (Kaggle / Hugging Face mirror by maharshipandya): https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset
- **File:** `dataset.csv` (about 114,000 tracks, 125 genres)
- **Collected:** *(add the collection date from the dataset page)*
- **Licence:** check the dataset page before publishing
- The data file is not included in this repository. Download it from the link above and place it next to the notebook.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook (VS Code)

## Project Structure

```
spotify-music-trends-analysis/
├── analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── dataset.csv   (not tracked: download separately)
└── outputs/      (created by the notebook)
```

## How to Run

1. Clone or download this repository
2. Create and activate a virtual environment
3. `pip install -r requirements.txt`
4. Download `dataset.csv` into the project folder
5. Open `analysis.ipynb` in VS Code and choose Run All

## Key Results

*(Add 3-5 findings with numbers after running the notebook.)*

## Limitations

- The dataset is a collection of available tracks, not representative of all listeners
- Popularity scores depend on the source and the collection date
- Correlations show association, not causes of a song's success
- No release-year column, so trends over time were not analysed

## Future Enhancements

- Add a dataset with release dates for trend analysis
- Compare specific artists
- Interactive dashboards (Plotly / Power BI)
- Clustering tracks by audio features
