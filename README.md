# 🌎 Country Data Analysis Project 🌎
This project is designed to analyze and compare data from various countries, utilizing Wikipedia pages as the primary data source. The project involves downloading country pages, extracting infobox data, computing similarity matrices, and performing clustering analysis. The goal is to provide insights into the similarities and differences between countries based on their Wikipedia data.

## 🚀 Features
- Download Wikipedia pages for a list of countries
- Extract infobox data from the downloaded pages
- Compute similarity matrices for country trees
- Perform Hierarchical Agglomerative Clustering (HAC) and K-Medoids clustering
- Save and retrieve data from a MongoDB database
- Provide a Flask API for interacting with the database

## 🛠️ Tech Stack
- Python 3.x
- `requests` library for sending HTTP requests
- `BeautifulSoup` library for parsing HTML pages
- `json` library for handling JSON data
- `csv` library for reading CSV files
- `argparse` library for parsing command-line arguments
- `concurrent.futures` library for parallelizing tasks
- `ted_distance` module for computing tree edit distances
- `flask` library for building the API
- `flask_cors` library for enabling CORS
- `pymongo` library for interacting with the MongoDB database
- `MongoDB` for storing and retrieving data

## 💻 Usage
1. Download Wikipedia pages for a list of countries using `download_pages.py`
2. Extract infobox data from the downloaded pages using `extract_infobox.py`
3. Compute similarity matrices for country trees using `compute_similarity_matrix.py`
4. Perform HAC and K-Medoids clustering using `clustering/hac.py` and `clustering/kmedoids.py`
5. Save and retrieve data from the MongoDB database using `db/api.py`

## 📂 Project Structure
```markdown
.
├── download_pages.py
├── extract_infobox.py
├── compute_similarity_matrix.py
├── clustering
│   ├── hac.py
│   ├── kmedoids.py
├── db
│   ├── api.py
│   ├── db_config.py
│   ├── init_db.py
├── scripts
│   ├── build_trees.py
│   ├── clean_infobox.py
├── requirements.txt
```
