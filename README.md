✈️ Travel Behaviour Analysis Using Clustering Algorithms
📌 Project Overview

This project focuses on analyzing customer travel behaviour using Unsupervised Machine Learning techniques. The main objective is to identify different groups of travellers based on their age, annual income, travel frequency, and travel budget.

By applying clustering algorithms, this project identifies customer travel patterns and helps understand different traveller segments.

🎯 Project Objectives
Analyze customer travel behaviour.
Identify different traveller groups based on their characteristics.
Apply K-Means Clustering and Hierarchical Clustering.
Compare the performance of both clustering algorithms.
Visualize the clusters using scatter plots and dendrograms.
Evaluate clustering quality using the Silhouette Score.
📂 Dataset Description

The dataset contains 200 customer records and 5 columns.

Column Name	Description
CustomerID	Unique customer identification
Age	Age of the customer
Annual Income (K$)	Annual income in thousands of dollars
Travel Frequency	Number of trips per year
Travel Budget (K$)	Annual travel expenditure in thousands of dollars
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
SciPy
🤖 Clustering Algorithms Used
1. K-Means Clustering

K-Means is an unsupervised machine learning algorithm that divides the dataset into a predefined number of clusters based on similarities between data points.

2. Hierarchical Clustering

Hierarchical Clustering groups similar customers into clusters using a hierarchical structure. Ward linkage is used to minimize within-cluster variance.

📊 Data Preprocessing

The following preprocessing steps are performed:

Load the dataset using Pandas.
Select relevant numerical features.
Standardize the data using StandardScaler.
Apply clustering algorithms.
Assign cluster labels to customers.
📈 Data Visualization

The project uses different visualizations to understand customer groups:

Scatter plots to display different travel behaviour clusters.
Dendrogram to visualize hierarchical relationships.
Side-by-side comparison of K-Means and Hierarchical Clustering.
📌 Identified Travel Behaviour Groups

The project explores five potential customer segments:

Budget Travellers – Customers with lower travel budgets.
Luxury Travellers – Customers with higher travel budgets.
Frequent Travellers – Customers who travel more frequently.
Occasional Travellers – Customers who travel less frequently.
Moderate Travellers – Customers with moderate travel spending.

Note: These group descriptions are illustrative and should be validated using the actual cluster characteristics.

📏 Model Evaluation

The Silhouette Score is used to evaluate the quality of clustering.

A score closer to +1 indicates well-separated clusters.
A score around 0 indicates overlapping clusters.
A negative score may indicate incorrect cluster assignments.
🚀 How to Run the Project
Step 1: Clone the repository
bash
git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Install the required libraries
bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy

Step 3: Run the Python program
bash
python travel_clustering.py

🎯 Project Outcome

This project demonstrates how Unsupervised Machine Learning can be applied to travel behaviour analysis. By comparing K-Means and Hierarchical Clustering, different customer travel patterns can be identified and visualized.

The analysis can help travel agencies understand customer preferences, develop targeted marketing strategies, and improve travel service recommendations.

👩‍💻 Author

Created as a Machine Learning / Data Science project using Python.

⭐ If you find this project interesting, feel free to explore the repository!
