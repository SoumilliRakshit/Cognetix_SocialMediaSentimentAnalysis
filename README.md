# Social Media Sentiment Analysis

## Overview
This project focuses on analyzing public sentiment towards brands, products, or events using social media data (tweets). The goal is to categorize posts into Positive, Negative, or Neutral sentiments, helping businesses understand public perception and improve marketing strategies.

The dataset is automatically downloaded from the **Sentiment140 dataset**, ensuring reproducibility and ease of use.

## Dataset
Dataset used: [Sentiment140](http://cs.stanford.edu/people/alecmgo/trainingandtestdata.zip)  
Columns include:  
- target (0 = Negative, 2 = Neutral, 4 = Positive)  
- id  
- date  
- flag  
- user  
- text  

## Features / Steps
1. Download and extract dataset automatically  
2. Clean and preprocess text (remove URLs, mentions, hashtags, special characters, stopwords)  
3. Map numeric targets to sentiment categories (Positive/Negative/Neutral)  
4. Visualize sentiment distribution using bar charts  
5. Generate word clouds for Positive and Negative tweets  
6. Analyze sentiment trends over time  
7. Save cleaned and labeled dataset for reporting or further analysis  

## How to Run
1. Clone the repository  
2. Open the Colab notebook  
3. Run all cells — dataset will download automatically, preprocessing, analysis, and visualizations will be generated  

## Libraries Used
- pandas  
- matplotlib  
- wordcloud  
- nltk  

## Insights & Business Use
- Identify overall sentiment trends towards a brand/product  
- Detect spikes in negative sentiment for immediate action  
- Visualize commonly discussed terms via word clouds  
- Use sentiment insights to shape marketing campaigns, engagement strategies, and customer experience improvements
