# netflix_tvshows_and_movies
# Task 1: Data Cleaning and Preprocessing

## Objective
Clean and prepare a raw dataset that has missing values, duplicates and inconsistent formats, so that it is ready for analysis.

## Dataset
Netflix Movies and TV Shows (Kaggle, by Shivam Bansal)
Link: https://www.kaggle.com/datasets/shivamb/netflix-shows
File used: netflix_titles.zip

## Tools Used
- Python 3
- Pandas
- Google Colab

## Files in this Repository
| File | Description |
|---|---|
| netflix_titles.zip | Raw dataset |
| netflix_cleaned.csv | Cleaned dataset |
| netflix_shows_task_1.ipynb | Cleaning code with outputs |
| screenshots/ | Before and after screenshots |

## Cleaning Steps
1. **Column names:** converted to lowercase and replaced spaces with underscores.
2. **Duplicates:** checked using `duplicated()` and removed using `drop_duplicates()`.
3. **Misplaced values:** a few rows had duration stored in the rating column, so they were moved to the duration column.
4. **Text standardization:** removed extra spaces and fixed case in type, rating and country.
5. **Missing values:**
   - director, cast and country filled with "Unknown"
   - rating filled with "Not Rated"
   - a few rows with null date_added or duration were dropped
6. **Date format:** date_added converted to datetime and formatted as dd-mm-yyyy.
7. **Data types:** release_year converted to int. duration split into duration_value (int) and duration_unit.
8. **Outliers:** IQR method applied on movie duration. Outliers are flagged in the duration_outlier column and not removed, because they are valid long or short movies.

## Summary of Changes
| Metric | Before | After |
|---|---|---|
| Total rows | [number] | [number] |
| Duplicate rows | [number] | 0 |
| Null in director | [number] | 0 |
| Null in cast | [number] | 0 |
| Null in country | [number] | 0 |
| Null in rating | [number] | 0 |
| Null in date_added | [number] | 0 |

- Rows dropped (null date_added or duration): [number]
- Movie duration outliers flagged: [number]
- Date format: "September 25, 2021" changed to 25-09-2021

## Screenshots

### 1. Null values before cleaning
<img width="1404" height="491" alt="image" src="https://github.com/user-attachments/assets/37d93aa5-45d5-4d6b-a0f0-b1a5d5477c57" />

### 2. Quality check after cleaning
<img width="1346" height="675" alt="After_cleaning_screenshot_1" src="https://github.com/user-attachments/assets/b623f41d-527d-451b-b165-6100a8a4a357" />

<img width="1346" height="507" alt="After_cleaning_screenshot_2" src="https://github.com/user-attachments/assets/53b6aad4-e898-43d5-8639-4c22f7363c6b" />


### 3. Cleaned data preview
<img width="1324" height="648" alt="Clean_data_screenshot_1" src="https://github.com/user-attachments/assets/82d8a40e-a6b1-4bbe-ac2e-40355c9689d5" />

<img width="1327" height="644" alt="Clean_data_screenshot_2" src="https://github.com/user-attachments/assets/0f527863-fcf0-4e81-8b92-260e9bda1cac" />



## Key Learnings
- Handling missing values using `fillna()` and `dropna()`
- Removing duplicates and standardizing text values
- Converting date formats and fixing data types
- Detecting outliers using the IQR method
- Checking data quality before analysis

## How to Run
1. Download `netflix_titles.zip` and place it in the same folder as the notebook
2. Open the notebook in Google Colab or Jupyter
3. Run all cells from top to bottom
4. The cleaned file `netflix_cleaned.csv` will be generated
