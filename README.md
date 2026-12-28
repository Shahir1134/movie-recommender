# 🎬 Movie Recommender System

A content-based Movie Recommendation System built using Python and Streamlit. It recommends movies similar to your selected movie by analyzing movie overviews and calculating similarity between them.

## 🚀 Overview

Ever wondered what to watch next?

This application helps you discover movies based on your interests. Simply select a movie, click **Recommend**, and get five similar movie suggestions along with their posters.

The recommendation engine uses Natural Language Processing (NLP) techniques to compare movie descriptions and identify similar content.

## ✨ Features

- **Movie Selection:** Choose a movie from the available TMDB dataset.
- **Content-Based Recommendations:** Get five movies similar to your selected movie.
- **Text Vectorization:** Uses CountVectorizer to convert movie descriptions into numerical vectors.
- **Cosine Similarity:** Measures similarity between movies.
- **Movie Posters:** Fetches posters dynamically using the TMDB API.
- **Interactive Interface:** Built with Streamlit for a simple and easy-to-use experience.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| Pandas | Data loading and manipulation |
| Scikit-learn | Text vectorization and similarity calculation |
| NumPy | Numerical operations |
| Requests | TMDB API requests |
| TMDB Dataset | Movie information and credits |

## 🧠 How It Works

1. **Data Loading:** Loads movie information and credits from the TMDB 5000 dataset.
2. **Data Preprocessing:** Merges both datasets and selects relevant movie information.
3. **Text Vectorization:** Uses CountVectorizer with a maximum of 5,000 features to convert movie overviews into numerical vectors.
4. **Similarity Calculation:** Uses cosine similarity to calculate how closely movies are related.
5. **Recommendation:** Finds the five most similar movies, excluding the selected movie.
6. **Poster Fetching:** Retrieves movie posters through the TMDB API.

## 📂 Project Structure

```text
movie-recommender/
│
├── app.py                  # Main Streamlit application
├── requirements.txt        # Python dependencies
├── tmdb_5000_movies.csv    # Movie metadata
├── tmdb_5000_credits.csv   # Movie cast and crew data
└── README.md               # Project documentation
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shahir1134/movie-recommender.git
```

### 2. Navigate to the Project

```bash
cd movie-recommender
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
pip install requests
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 📊 Dataset

This project uses the **TMDB 5000 Movie Dataset**, containing:

- Movie titles and overviews
- Genres and keywords
- Cast information
- Crew information
- Movie IDs and other metadata

## 🎯 Learning Outcomes

Through this project, I explored:

- Content-based recommendation systems.
- Text preprocessing and feature extraction.
- CountVectorizer and cosine similarity.
- Working with real-world datasets using Pandas.
- Integrating external APIs.
- Building interactive applications with Streamlit.

## 🙌 Acknowledgements

- [The Movie Database (TMDB)](https://www.themoviedb.org/) for movie data and poster images.
- [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) for the dataset.

---

**Built with Python ❤️**
