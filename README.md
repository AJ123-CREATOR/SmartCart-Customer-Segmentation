# SmartCart — Customer Segmentation

SmartCart is an unsupervised machine learning project I built to explore customer behaviour and discover meaningful customer segments using purchase and engagement data.

## The Problem

E-commerce businesses often use the same marketing strategy for every customer, even though customers differ in their spending habits, engagement and purchasing behaviour. This can lead to inefficient marketing and missed opportunities to retain valuable customers.

## The Solution

SmartCart uses clustering algorithms to group customers based on shared characteristics, such as income, purchase frequency, total spending and website activity.

These segments can help businesses understand their customers better and explore more personalised marketing and retention strategies.

## Dataset

The [dataset](smartcart_customers.csv) contains **2,240 customer records and 22 attributes**, covering demographics, spending across product categories, purchase frequency, website visits and campaign response.

After filling 24 missing income values and removing four outlier records, I retained **2,236 customers** for clustering.

## What I Did

- Cleaned the dataset and explored customer behaviour through visualizations.
- Engineered features including age, customer tenure, total spending and total children.
- Applied one-hot encoding and standardization.
- Used PCA to reduce 18 numerical features to three principal components.
- Explored the number of clusters using the Elbow Method and Silhouette Score.
- Implemented K-Means and Agglomerative Clustering.
- Visualized the clusters in 3D and analysed their characteristics.

## Results

The Elbow Method suggested four clusters. I explored this configuration with both clustering algorithms and used Agglomerative Clustering for the final customer profiles.

| Algorithm | Silhouette score (4 clusters) |
| :--- | ---: |
| K-Means | 0.3581 |
| **Agglomerative Clustering** | **0.3793** |

These scores were calculated in a separate rerun of the notebook's clustering methodology.


## Technologies Used

Python · pandas · Matplotlib · Seaborn · scikit-learn · kneed · Jupyter Notebook

## How to Run

Install the required libraries:

```bash
python -m pip install pandas matplotlib seaborn scikit-learn kneed notebook
```

Launch Jupyter Notebook:

```bash
python -m notebook
```

Open [SmartCart_Project.ipynb](SmartCart_Project.ipynb) and run all cells. Keep the CSV file in the same folder as the notebook.


**Developed by Arihant Chhajer**
