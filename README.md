# Resume-Based Job Recommendation System

Matches a resume to job postings and shows the top 5 jobs.

## Features
- Salary analysis by experience level, job title, location and work type
- Keyword-based skill extraction
- Job matching with TF-IDF and cosine similarity
- Seniority prediction with Logistic Regression
- Salary prediction with Linear Regression
- Skill gap suggestions

## Results
| Model | Metric | Score |
|---|---|---|
| Salary prediction | Mean Absolute Error | about 31,998 |
| Salary prediction | R² | 0.33 |
| Seniority classification | Accuracy | 0.68 |

## Dataset
Uses `postings.csv` (123,849 job postings, 31 columns), not included in this repository.

## How to run
1. Install: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
2. Place `postings.csv` where the notebook can read it and check the path in the `read_csv` line.
3. Run `jupyter notebook`, open the project notebook and run the cells in order.

## Limitations
- Salary predictions are rough estimates (R² of 0.33).
- Skill extraction matches substrings, so "excel" also matches "excellent".
