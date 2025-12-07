# 📺 Netflix Data Analysis & Recommendation System

A comprehensive Exploratory Data Analysis (EDA) project analyzing Netflix's content catalog, featuring data cleaning, visualization, and a content-based recommendation system.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Key Findings](#key-findings)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Visualizations](#visualizations)
- [Recommendation System](#recommendation-system)


## 🎯 Overview

This project provides an in-depth analysis of Netflix's content library, exploring patterns in content types, genres, ratings, geographic distribution, and temporal trends. The analysis includes:

- **Data Cleaning & Preprocessing**: Handling missing values, data type conversions, and feature engineering
- **Exploratory Data Analysis**: Comprehensive statistical analysis and pattern identification
- **Visualizations**: Interactive charts and graphs using Matplotlib, Seaborn, and Plotly
- **Recommendation System**: Content-based recommendation engine using TF-IDF and cosine similarity
- **Business Insights**: Strategic recommendations based on data-driven findings

## 📊 Dataset

The dataset contains information about Netflix movies and TV shows:

- **Source**: [Netflix Titles Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Records**: 8,807 titles
- **Features**: 12 columns including type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, and description
- **Time Period**: Content from 1920s to 2021

### Dataset Columns

| Column | Description |
|--------|-------------|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Name of the title |
| `director` | Director(s) of the content |
| `cast` | Main cast members |
| `country` | Country of production |
| `date_added` | Date added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating (TV-MA, PG-13, etc.) |
| `duration` | Length (minutes for movies, seasons for TV shows) |
| `listed_in` | Genre categories |
| `description` | Brief description of the content |

## ✨ Features

### 1. Data Cleaning & Feature Engineering
- ✅ Handled missing values in director, cast, and country columns
- ✅ Fixed swapped duration and rating values
- ✅ Converted date columns to datetime format
- ✅ Created derived features (content age, years to Netflix, genre counts, etc.)
- ✅ Categorized ratings into Kids, Teens, and Adults

### 2. Exploratory Data Analysis
- 📈 Content type distribution (Movies vs TV Shows)
- 🌍 Geographic analysis of content production
- ⏰ Temporal patterns and seasonality analysis
- 🎭 Genre analysis and clustering
- 🎯 Rating and audience segmentation
- 👥 Director and cast network analysis

### 3. Visualizations
- Interactive charts using Plotly
- Statistical visualizations with Matplotlib and Seaborn
- Geographic distribution maps
- Time series analysis
- Genre word clouds

### 4. Recommendation System
- Content-based filtering using TF-IDF vectorization
- Cosine similarity for finding similar titles
- Recommendations based on director, cast, genre, and description

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Netflix_EDA.git
   cd Netflix_EDA
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

   Or install individually:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn wordcloud country-converter missingno jupyter
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## 📖 Usage

### Running the Analysis

1. **Basic EDA Notebook** (`Netflix-EDA.ipynb`)
   - Open and run all cells sequentially
   - This notebook covers basic data cleaning and visualization

2. **Advanced Analysis Notebook** (`Netflix-GlobalAnalysis_RecommendationEngine.ipynb`)
   - Comprehensive analysis with advanced visualizations
   - Includes recommendation system implementation
   - Run cells sequentially

### Using the Recommendation System

```python
# Example: Get recommendations for a title
recommendations = get_recommendations('Stranger Things', n_recommendations=10)
print(recommendations)
```

## 🔍 Key Findings

### Content Distribution
- **69.6%** of content are Movies, **30.4%** are TV Shows
- Movies dominate across most years except 2021

### Geographic Insights
- **United States** leads in content production (42% of total)
- Top 5 countries: United States, India, United Kingdom, Japan, South Korea
- Strong international presence with content from 100+ countries

### Temporal Patterns
- **Peak content year**: 2019 (1,999 titles added)
- **Peak month**: July (819 titles)
- **Most active weekday**: Friday
- **Peak season**: Summer

### Ratings & Audience
- **46.7%** of content targets Adults (TV-MA, R, NC-17)
- **43.1%** targets Teens (TV-PG, PG, PG-13, TV-14)
- **10.2%** targets Kids (TV-Y, TV-Y7, TV-G, G)

### Genre Analysis
- Top genres: International Movies, Dramas, Comedies
- Most movies are 75-125 minutes long
- Most TV shows have only 1 season

### Content Age
- Average content age: ~10 years
- Average time from release to Netflix: ~1 year

## 📁 Project Structure

```
Netflix_EDA/
│
├── Netflix-EDA.ipynb                          # Basic EDA notebook
├── Netflix-GlobalAnalysis_RecommendationEngine.ipynb  # Advanced analysis
├── netflix_titles.csv                         # Dataset
├── README.md                                   # This file
└── requirements.txt                            # Python dependencies
```

## 🛠️ Technologies Used

- **Python 3.8+**: Programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Static visualizations
- **Seaborn**: Statistical visualizations
- **Plotly**: Interactive visualizations
- **Scikit-learn**: Machine learning (TF-IDF, cosine similarity)
- **WordCloud**: Text visualization
- **Jupyter Notebook**: Interactive development environment

## 📈 Visualizations

The project includes various visualizations:

1. **Content Type Distribution**: Pie charts and bar charts
2. **Geographic Maps**: Choropleth maps showing content distribution
3. **Temporal Analysis**: Time series plots, seasonal patterns
4. **Genre Analysis**: Bar charts, word clouds, correlation matrices
5. **Rating Distribution**: Stacked bar charts, pie charts
6. **Director/Cast Analysis**: Network graphs and frequency charts

## 🤖 Recommendation System

The recommendation system uses:

- **TF-IDF Vectorization**: Converts text features (description, genre, cast, director) into numerical vectors
- **Cosine Similarity**: Measures similarity between content items
- **Content-Based Filtering**: Recommends titles similar to user preferences

### Features Used for Recommendations:
- Director
- Cast
- Country
- Genre (listed_in)
- Description
- Rating

## 💡 Business Insights

### Strategic Recommendations:

1. **Content Mix**: Increase TV Show content to 40% for better engagement
2. **Geographic Expansion**: Invest in local content for underserved markets
3. **Release Timing**: Strategic releases during peak months (December/January)
4. **Genre Diversification**: Explore underrepresented genres to attract niche audiences
5. **Content Freshness**: Focus on newer content (< 5 years old) for younger demographics
