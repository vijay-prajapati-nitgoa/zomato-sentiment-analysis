Zomato Restaurant Analysis & Sentiment Analysis (ML + NLP Project)
📌 Project Description

This project focuses on analyzing Zomato restaurant data and performing Sentiment Analysis on customer reviews using Machine Learning and Natural Language Processing (NLP).

It includes:

Data Cleaning & Preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering
Statistical Analysis
Text Processing (NLP)
Sentiment Classification
📂 Dataset

The project uses two datasets:

Restaurant Reviews Dataset
10,000 rows and 7 columns
Contains: Review, Rating, Reviewer, Time, etc.
Restaurant Metadata Dataset
105 rows and 6 columns
Contains: Name, Cost, Cuisines, Timings, etc.
⚙️ Project Workflow
🔹 1. Data Loading
Loaded datasets using Pandas
Displayed first & last rows
🔹 2. Data Cleaning
Removed duplicate values (36 duplicates found)
Handled missing values
Converted data types (e.g., Rating from string to float)
🔹 3. Feature Engineering
Extracted:
Year, Month, Hour from Time
Total Reviews & Followers from Metadata
Created new features like:
Total_Cuisine_Count
🔹 4. Data Analysis (EDA)
Distribution plots for Cost, Rating, Followers
Top expensive restaurants
Cuisine analysis
Reviewer analysis

👉 Example insights:

Cost distribution varies widely
Some restaurants dominate in followers and reviews
🔹 5. Data Visualization
Bar plots
Heatmaps (missing values, correlation)
Scatter plots
Pie charts
🔹 6. Statistical Analysis
Applied hypothesis testing using linear regression
Found relationships between:
Cost and Rating
Cuisine count and Rating
🔹 7. NLP (Text Processing)

Steps applied:

Lowercasing
Removing punctuation
Removing stopwords
Tokenization
Lemmatization
🔹 8. Text Vectorization
Used TF-IDF Vectorizer to convert text into numerical form
🔹 9. Machine Learning Model
Logistic Regression used for classification
Model trained on processed review text
📊 Sample Output
Input: The food was amazing and service was excellent!
Output: Positive 😊

Input: Very bad experience, not recommended.
Output: Negative 


🛠️ Technologies Used
Python 🐍
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
NLTK
🎯 Key Learnings
Real-world data preprocessing
NLP pipeline implementation
Feature engineering
Data visualization techniques
Machine learning model building
🚀 Future Improvements
Use Deep Learning models (LSTM, BERT)
Deploy using Streamlit/Web App
Improve model accuracy
