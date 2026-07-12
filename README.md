# Bumble Dataset Analysis with Python

An exploratory data analysis of an anonymised Bumble dataset examining how zodiac sign, gender and relationship status are associated with user-engagement measures.

## Project objectives

- Compare engagement across zodiac signs
- Examine differences by gender
- Compare available and married user groups
- Identify unusual categories and possible data-quality issues
- Translate grouped patterns into clear analytical observations

## Dataset

The repository includes `bumble.csv`, an aggregated dataset containing fields such as:

- `sign_clean` — standardised zodiac sign
- `gender` — user gender
- `status` — relationship status
- Aggregated numerical engagement measures

The data is anonymised and used for educational analysis.

## Analytical workflow

1. Load and inspect the dataset
2. Standardise zodiac-sign values
3. Review missing and unknown categories
4. Aggregate engagement by zodiac sign
5. Compare engagement by gender and relationship status
6. Visualise category-level patterns
7. Identify limitations and potential data-quality bias

## Key observations

- Engagement varies across zodiac-sign groups.
- Female users show slightly higher average engagement in the available data.
- Users marked as available generally show higher engagement than married users.
- The `Unknown` zodiac category has unusually high values and should be interpreted cautiously because it may reflect data-quality or grouping bias.

These are descriptive associations and should not be interpreted as causal relationships.

## Tools

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Repository contents

```text
Bumble-Dataset-Analysis-Python/
├── Bumble_Dataset.ipynb
├── bumble.csv
└── README.md
```

## Run locally

```bash
git clone https://github.com/chandra56ashu/Bumble-Dataset-Analysis-Python.git
cd Bumble-Dataset-Analysis-Python
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

## Limitations

- The dataset is aggregated rather than individual user-level data.
- No time-based or cohort analysis is included.
- Results indicate patterns in the supplied data, not causal effects.
- Some category-level results may be influenced by small groups or unknown values.

## Possible extensions

- Add statistical hypothesis tests
- Analyse age or location if those variables become available
- Build an interactive dashboard
- Add time-series or cohort analysis

## Author

Ashutosh Chandra
