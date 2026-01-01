# 🎵 Music Recommendation System


This project is a **Music Recommendation System** built using Python. It utilizes a dataset of 50,000 Spotify songs to suggest similar tracks based on features such as genre, popularity, streams, and various text-based metadata (artist, album, composer, etc.). The system uses a **K-Nearest Neighbors (KNN)** approach with cosine similarity to find the most relevant recommendations.

---

## 🚀 Features

* **Data Cleaning:** Handles missing values for duration, language, and collaborations.
* **Feature Engineering:** Extracts release year, month, and day from dates; processes text data by removing punctuation.
* **Advanced Preprocessing:** Uses `ColumnTransformer` and `Pipeline` for:
* **TF-IDF Vectorization** for text features (Artist, Album, Label, etc.).
* **One-Hot Encoding** for categorical features (Genre, Explicit Content).
* **Min-Max Scaling** for numerical features (Popularity, Stream count).


* **Machine Learning:** Implements `NearestNeighbors` with a **cosine metric** for high-dimensional similarity matching.
* **Exploratory Data Analysis (EDA):** Visualizations for popularity trends across genres, explicit content, and release years.

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** * `pandas`, `numpy` (Data Manipulation)
* `matplotlib`, `seaborn` (Visualization)
* `scikit-learn` (Machine Learning & Preprocessing)



---

## 📊 Dataset Information

The dataset (`spotify_songs_dataset.csv`) contains 50,000 entries with 15 columns:

* **Identifier:** `song_id`, `song_title`
* **Metadata:** `artist`, `album`, `genre`, `release_date`, `language`, `label`, `composer`, `producer`, `collaboration`
* **Metrics:** `duration`, `popularity`, `stream`
* **Content:** `explicit_content`

---

## ⚙️ How It Works

1. **Preprocessing:** Text features are combined and converted into numerical vectors using TF-IDF. Numerical features like popularity and streams are normalized.
2. **Model Training:** A `NearestNeighbors` model is fitted on the processed feature matrix using the `brute` algorithm and `cosine` similarity.
3. **Recommendation:** When a user inputs a song title, the system:
* Locates the song's feature vector.
* Searches for the  closest vectors in the training set.
* Returns the titles of the most similar songs.



---

## 💻 Usage

To get recommendations, use the `get_recommendations` function:

```python
# Example: Get 5 recommendations for the song 'Piece'
get_recommendations('Piece', n_recommendations=5)

```

**Sample Output:**

```text
Recommendations for 'Piece':
- Travel sea
- Appear discover
- Meeting
- Out wall us
- Station account

```

---

## 📈 Analysis Results

Based on the EDA performed in the notebook:

* **Popularity by Genre:** Analyzed distribution to identify high-performing music styles.
* **Explicit Content:** Compared popularity metrics between explicit and non-explicit tracks.
* **Temporal Trends:** Tracked the average popularity of music over several decades.

---
