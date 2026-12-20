# 🎬 Movie Recommender System

A **Content-Based Movie Recommendation System** built using Python and Machine Learning techniques. The system recommends movies similar to a user's selected movie using metadata and Cosine Similarity.

## Project Overview

This project uses two TMDB datasets containing movie information and credits to generate movie recommendations based on content similarity.

The recommendation system considers the following features:

- Movie Overview
- Genres
- Keywords
- Top 3 Cast Members
- Director

These features are combined into a single text column called `tags`, which is processed and converted into numerical vectors.

**Cosine Similarity** is then used to identify and recommend the five most similar movies.

## Technologies Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F3C?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=flat-square&logo=anaconda&logoColor=white)

## Machine Learning Workflow

1. **Data Loading:** Load and merge the two movie datasets.
2. **Data Cleaning:** Handle missing values and remove unnecessary columns.
3. **Feature Extraction:** Extract relevant movie features such as genres, keywords, cast, and director.
4. **Feature Combination:** Combine extracted features into a single `tags` column.
5. **Text Preprocessing:** Apply text preprocessing using Porter Stemmer.
6. **Vectorization:** Convert text into numerical vectors using CountVectorizer.
7. **Similarity Calculation:** Calculate movie similarity using Cosine Similarity.
8. **Recommendation:** Return the top 5 most similar movies.

## Project Structure

```text
movie-recommender/
│
├── dataset/
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
│
├── movie-recommender.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd movie-recommender
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Project

Open `movie-recommender.ipynb` in Jupyter Notebook and execute the cells sequentially.

## Example

**Input Movie:** Avatar

**Output:** The system returns five similar movie recommendations based on content similarity.

## Dataset

This project uses the **TMDB 5000 Movies and Credits** datasets.

The datasets contain movie metadata, including titles, overviews, genres, keywords, cast, and crew information.

## Future Improvements

- Build an interactive web application using Streamlit.
- Display movie posters and additional information.
- Improve the recommendation interface.
- Deploy the recommendation system online.

## Author

**Your Name**

---

If you found this project useful, consider giving the repository a star!