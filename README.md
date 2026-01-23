**Amazon Product Data Analysis (R Project)**
**Overview**
This project analyzes an Amazon product dataset using R and the tidyverse ecosystem. The goal is to clean, tidy, explore, and visualize product pricing, discounts, ratings, and review engagement across categories. The analysis is documented in an R Markdown file and rendered as an HTML report.

**Project Objectives**
1. Import and inspect a real-world dataset

2. Handle missing values and clean inconsistent data

3. Engineer meaningful variables (pricing tiers, rating categories, discount metrics)

4. Perform exploratory data analysis (EDA)

5. Apply grouping, summarization, and join operations

6. Create informative visualizations

7. Tools & Libraries

**This project was built using:**

R

R Markdown

tidyverse

dplyr

readr

knitr

ggplot2

Dataset

**Source**: Amazon product listings (CSV format)

**Key variables include:**

actual_price

discounted_price

discount_percentage

rating

rating_count

category

⚠️ Note: The dataset file path is currently set to a local machine path. Update the path before running the project.

**Data Cleaning & Tidying**
The dataset undergoes the following transformations:

Conversion of price and percentage columns from text to numeric values

Removal of rows with missing critical values (price and rating)

**Creation of new variables:**

Discount amount and calculated discount percentage

Price categories (Budget, Mid-range, Premium, Luxury)

Rating categories (Poor to Excellent)

Review engagement levels

Extraction and cleaning of main product categories

Conversion of categorical variables into ordered factors

**Exploratory Data Analysis**

The analysis includes:

Summary statistics by main product category

Summary statistics by price category

Average ratings, prices, discounts, and review counts

Comparison of customer engagement across product tiers

Join Operations

A lookup table is created to:

Join average category prices back into the main dataset

Enable comparisons between individual products and category-level averages

**Visualizations**

The project includes the following plots:

Distribution of product ratings

Relationship between discounted price and rating (log-scaled)

Rating density by price category

Average discounted price by main product category

Average rating by main product category

All visualizations are created using ggplot2.

How to Run the Project

Install required packages:

install.packages(c("tidyverse", "readr", "dplyr", "knitr"))


Open the .Rmd file in RStudio

Update the dataset file path:

read_csv("path/to/amazon.csv")


Knit the document to HTML

Output

An HTML report containing:

Cleaned data samples

Summary tables

Visualizations

Key insights from exploratory analysis

**Author**

LM
Date: December 1, 2025
