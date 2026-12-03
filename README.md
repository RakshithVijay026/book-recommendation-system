# Book Recommendation System

A hybrid book recommendation project combining item-based collaborative filtering with popularity-based recommendations and a fallback for users not represented in the trained interaction data.

## Project overview

The notebook loads book metadata, user information and ratings; performs data-quality checks and exploratory analysis; prepares user–item interactions; compares recommendation strategies; evaluates ranking quality; builds a hybrid recommendation artifact; and generates a Streamlit application.

## Problem statement

Readers face a large catalogue and may not know which books to explore next. This project uses historical rating interactions to recommend books to known users and provides popularity-based recommendations when a user is unknown to the model.

## Datasets

The project uses three supplied files:

| File | Rows | Columns |
|---|---:|---:|
| `data/Books.csv` | 271,360 | 8 |
| `data/Users.csv` | 278,858 | 3 |
| `data/Ratings.csv` | 1,149,780 | 3 |

Books contains ISBN, title, author, publication year, publisher and image URLs. Users contains user ID, location and age. Ratings contains user ID, ISBN and rating.

The source files were uploaded with `.xls` extensions but their contents are comma-separated text. They are stored here using the correct `.csv` extension.

## Dataset visualization

![Book rating distribution](assets/book_rating_distribution.png)

## Workflow

1. Inspect datasets, dimensions, duplicates, data types and missing values.
2. Explore book, user and rating data.
3. Clean book metadata and rating interactions.
4. Apply user/item filtering and prepare a train/test evaluation split.
5. Build sparse user–item interaction matrices.
6. Compare popularity-based, user-based collaborative filtering, item-based collaborative filtering and hybrid recommendations.
7. Evaluate ranking performance at 10 recommendations.
8. Train the final recommendation artifact and verify known-user recommendations and unknown-user fallback.
9. Generate the Streamlit application package.

## Recommendation approaches

- Popularity-based recommendation
- User-based collaborative filtering
- Item-based collaborative filtering
- Hybrid: item-based collaborative filtering + popularity fallback

## Evaluation results

The notebook reports the following comparison over 3,138 evaluated users:

| Model | Precision@10 | Recall@10 | F1@10 | Catalog coverage |
|---|---:|---:|---:|---:|
| Hybrid (Item-based CF + Popularity) | 0.0048 | 0.0478 | 0.0087 | 0.2133 |
| Popularity-based | 0.0028 | 0.0284 | 0.0052 | 0.0034 |
| User-based Collaborative Filtering | 0.0013 | 0.0127 | 0.0023 | 0.5542 |
| Item-based Collaborative Filtering | 0.0011 | 0.0112 | 0.0020 | 0.7519 |

The hybrid approach is selected based on the measured ranking results. Absolute ranking metrics are low, reflecting the sparsity of the recommendation task.

The notebook's deployment preparation reports 5,884 users and 8,462 catalogue items in its deployment subset. It verifies known-user recommendations and the popularity fallback for an unknown user.

## Repository structure

```text
book-recommendation-system/
├── assets/
├── data/
│   ├── Books.csv
│   ├── Users.csv
│   └── Ratings.csv
├── notebooks/
│   └── book_recommendation_system.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/<your-username>/book-recommendation-system.git
cd book-recommendation-system

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/book_recommendation_system.ipynb` and run all cells. The notebook searches the repository's `data/` directory for the three CSV files.

## Deployment

The notebook includes cells that generate the recommendation artifact and a Streamlit deployment directory with the application, catalogue data, supporting model data and requirements. Run the deployment-generation cells, then start the generated application with:

```bash
streamlit run app.py
```

Run this command from the generated deployment directory.

## Limitations and future work

- User–item interactions are sparse.
- Cold-start users rely on the popularity fallback.
- Ranking metrics can be improved with richer item metadata, implicit-feedback methods and time-aware evaluation.
- Historical ratings may not represent current reader preferences.

## Author

**Rakshith**  
Data Science & Machine Learning  
[GitHub](https://github.com/)

## Application Preview

### Home Page
![Application Home Page](assets/app_home.png)

### Personalized Recommendations
![Personalized Recommendations](assets/personalized_recommendations.png)

### Explore Books
![Explore Books](assets/explore_books.png)

## Additional Visualizations

### Book Rating Distribution
![Book Rating Distribution](assets/book_rating_distribution.png)

### Highest Rated Books
![Highest Rated Books](assets/popular_books_highest_rated.png)

### Most Rated Books
![Most Rated Books](assets/popular_books_most_rated.png)
