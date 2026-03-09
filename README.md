# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built with Python that suggests similar movies based on genres, keywords, tagline, cast, and director using **TF-IDF Vectorization** and **Cosine Similarity**.

---

## 📌 Project Overview

Ever wondered how Netflix or IMDb recommends movies? This project replicates that idea using NLP techniques. Given a movie name, the system finds the closest match in the dataset and returns the **top 25 most similar movies**.

---

## 🗂️ Project Structure

```
├── movie_recommendation_system.ipynb   # Main notebook
├── movies.csv                          # Dataset (add manually)
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Files to ignore in Git
└── README.md                           # Project documentation
```

---

## 🧠 How It Works

1. **Feature Selection** — Combines `genres`, `keywords`, `tagline`, `cast`, and `director` into a single text feature per movie.
2. **TF-IDF Vectorization** — Converts the combined text into numerical feature vectors.
3. **Cosine Similarity** — Measures similarity between all movie vectors.
4. **Fuzzy Matching** — Uses `difflib` to find the closest movie title to user input.
5. **Top 25 Recommendations** — Returns the most similar movies ranked by similarity score.

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add the dataset
Place your `movies.csv` file in the root project folder.

### 4. Run the notebook
```bash
jupyter notebook movie_recommendation_system.ipynb
```

### 5. Enter a movie name when prompted
```
Enter Movie Name : Interstellar
```

---

## 📊 Example Output

```
Enter Movie Name : Interstellar

Suggested Movies :

1 . Interstellar
2 . The Martian
3 . Gravity
4 . 2001: A Space Odyssey
5 . Contact
...
```

---

## 🛠️ Tech Stack

- Python 3
- NumPy
- Pandas
- Scikit-learn (`TfidfVectorizer`, `cosine_similarity`)
- Difflib (fuzzy string matching)

---

## 📁 Dataset

The project uses a `movies.csv` file with movie metadata including `title`, `genres`, `keywords`, `tagline`, `cast`, and `director`.

> You can get a similar dataset from [Kaggle - TMDB Movie Metadata](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata).

---

## 🚀 Future Improvements

- Add a web UI using Streamlit or Flask
- Switch to collaborative filtering for personalized recommendations
- Deploy on Heroku / Render / Hugging Face Spaces

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
