# Iris Flower Data Analysis (EDA)

A beginner-level individual university project exploring how measurements differ among three Iris flower species using Python, Pandas and Matplotlib. No machine learning model is used.

**Author:** Khaled Mohd Talat Aburjea

## Dataset

[UCI Iris dataset](https://archive.ics.uci.edu/dataset/53/iris) — Fisher, R. A. (1936), [DOI: 10.24432/C56C76](https://doi.org/10.24432/C56C76). The included `iris.csv` contains 150 original records, four numeric measurements (sepal length, sepal width, petal length and petal width, in cm), and a species column. Dataset attribution belongs to its original creator.

## Workflow

1. Read and explore the CSV.
2. Check missing values and duplicate rows.
3. Remove one identical measurement row as a course-project cleaning choice (identical measurements do not necessarily prove the same specimen).
4. Calculate descriptive statistics, group means and correlations.
5. Visualize results and draw conclusions.

## Key findings

- Original records: 150; records after cleaning: 149.
- Missing values: 0; identical rows removed: 1.
- Petal length and width have a strong positive Pearson correlation (0.963).
- Setosa has the smallest mean petal length; Virginica has the largest.

| Species | Mean petal length (cm) |
| --- | ---: |
| Setosa | 1.46 |
| Versicolor | 4.26 |
| Virginica | 5.56 |

![Petal length and width](images/scatter_petal.png)

![Mean petal length](images/bar_mean_petal_length.png)

![Sepal length distribution](images/hist_sepal_length.png)

## Run locally

Tested with Python 3.13.5, pandas 2.2.3 and matplotlib 3.10.8.

From the repository root, run:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open `Iris_Analysis.ipynb` and run all cells. The notebook uses the included CSV and regenerates the three charts in `images/`. No internet is needed for the analysis after dependencies are installed.

## Project files

- [Analysis notebook](Iris_Analysis.ipynb)
- [Dataset](iris.csv)
- [Course report](docs/Iris_Flower_Research_Report.pdf)
- [Presentation](docs/Presentation.pptx)
- [Original infographic](images/Infographic.png) (150 refers to the original dataset)

The report, presentation and infographic are retained course artifacts; the notebook charts were regenerated for this repository.

## Limitations

This is an exploratory learning project using a small, well-known dataset. Correlation does not imply causation, and no predictive accuracy is claimed.
