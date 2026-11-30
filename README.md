# Netflix Movies and TV Shows Clustering

An unsupervised learning capstone exploring how Netflix titles can be grouped using their descriptions, genres and other catalog metadata. The dataset used in the notebook contains 7,787 titles and 12 attributes.

## Analysis

- Explore content types, countries, genres, ratings and release trends.
- Handle missing metadata and derive duration, season count and year-added features.
- Combine text features, apply TF-IDF and reduce dimensionality using Truncated SVD.
- Compare K-Means, agglomerative clustering and DBSCAN using silhouette scores and cluster interpretation.

## Findings

The notebook selects five K-Means clusters for their interpretability, including Indian films, Korean TV shows, US-focused content and international dramas. The clusters are useful for exploring catalog composition and potential content-based recommendations, rather than predicting actual viewer preferences.

## Reproduce the analysis

Open [the notebook](Netflix_Clustering_Capstone_Project.ipynb) to see the code, charts and saved results. Install dependencies with `pip install -r requirements.txt`. Obtain the original course dataset (`NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`) and update the CSV path in the notebook's data-loading cell before running it. The raw dataset is not included.

Independent educational capstone; not affiliated with Netflix.
