# 🎬 Exploring Netflix Movies of the 1990s

> Exploratory Data Analysis on Netflix's catalogue to uncover trends in 1990s cinema.  
> Completed as part of the **DataCamp Python Data Analysis** track.

---

## 📋 Project Overview

This project analyses Netflix movie data to help a fictional production company that specialises in nostalgic storytelling better understand the 1990s movie landscape. Using Python, the analysis filters, explores, and visualises patterns in movie durations and genres from that decade.

---

## 🎯 Objectives

- Find the **most frequent movie duration** among Netflix titles from 1990–1999
- Count the number of **short Action movies** (under 90 minutes) from the same period

---

## 🗂️ Dataset

**`netflix_data.csv`** — Netflix titles with the following fields:

| Column | Description |
|--------|-------------|
| `show_id` | Unique show identifier |
| `type` | Movie or TV Show |
| `title` | Title of the show |
| `director` | Director name |
| `cast` | Cast members |
| `country` | Country of origin |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `duration` | Duration in minutes |
| `description` | Short synopsis |
| `genre` | Genre of the title |

---

## 🛠️ Tools & Libraries

- **Python 3**
- **pandas** — data loading and filtering
- **NumPy** — logical array operations
- **Matplotlib** — visualisation

---

## 🔍 Approach

1. Load the dataset and inspect its structure
2. Filter to `Movie` type entries released between 1990 and 1999
3. Plot a histogram of movie durations and compute the median → stored as `duration`
4. Filter to Action genre, loop through rows, and count films under 90 minutes → stored as `short_movie_count`

---

## 📊 Key Outputs

| Variable | Description |
|----------|-------------|
| `duration` | Median movie duration (minutes) in the 1990s |
| `short_movie_count` | Number of short (<90 min) Action movies from the 1990s |

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-username/netflix-eda-1990s.git
cd netflix-eda-1990s
pip install pandas numpy matplotlib
jupyter notebook notebook.ipynb
```

---

## 📁 Repository Structure

```
├── netflix_data.csv      # Dataset
├── notebook.ipynb        # Analysis notebook
└── README.md
```

---

*Project completed on the [DataCamp](https://www.datacamp.com) platform.*
