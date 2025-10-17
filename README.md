# Chicago Crime Pattern Analysis

## Project Overview
This project explores crime patterns in the city of Chicago using publicly available datasets. The goal is to identify temporal and spatial trends in criminal activity and uncover insights that could help inform public policy, law enforcement strategies, or community safety initiatives.

## Objectives

- Analyze crime distribution by type
- Identify the most common types of crime and their hotspots
- Examine trends over time to assess seasonal or annual changes
- Visualize patterns to make findings interpretable and actionable

## Key Questions
- What are the most frequent crime types in Chicago?
- Which neighborhoods or districts experience the highest crime rates?
- Are there particular months, days, or hours when crimes spike?
- How have overall crime rates changed over the years?

## Dataset

Source:[Chicago Crime from 2001 to Present](https://catalog.data.gov/dataset/crimes-2001-to-present)
Size: ~7 million rows

## Methodology
1. Data Cleaning:
    Removed missing coordinates and irrelevant columns.
    Handled inconsistent date formats and encoded categorical variables.
2. Exploratory Data Analysis (EDA):
    Distribution of crimes by type, location, and year.
    Time-based trends (monthly and hourly patterns).
3. Visualization:
    Used matplotlib, seaborn, and plotly for interactive visualizations.
    Created heatmaps and bar charts to show hotspots and frequency.
4. Geospatial Analysis:
    Visualized crime incidents on Chicago maps using folium or geopandas
