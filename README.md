# University Student Performance Analysis and ML Data Preparation System

## Purpose
This PFAI minor assignment analyzes a 15-record student performance dataset, creates the five required visualizations, prepares a Pass/Fail target, and creates a reproducible train/test split. No machine learning model is trained.

The included student records are **sample data created for this assignment demonstration**. Replace them only if your instructor provides an approved dataset.

## Objectives

- Create a Pandas DataFrame with at least 15 student records.
- Inspect the dataset and calculate basic final-mark statistics.
- Generate five required charts and save them as PNG files.
- Identify performance patterns and write evidence-based observations.
- Create a binary `Pass` target column.
- Separate input features (`X`) and target (`y`).
- Split the data into training and testing portions using the specified settings.
- Track the project using Git and publish it on GitHub.



## Tools and libraries
- Python 3
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook



## Project files
- `Student_Performance_Analysis.ipynb` — complete notebook for Parts 1–6.
- `student_data.csv` — sample student dataset.
- `graphs/` — five generated PNG graphs.
- `requirements.txt` — required Python packages.
- `.gitignore` — excludes cache and temporary files.

## Features
1. Dataset creation and basic analysis.
2. Five required student-performance graphs.
3. Evidence-based interpretation.
4. Pass/Fail target and feature/target selection.
5. Train/test split with `test_size=0.25` and `random_state=42`.
6. Git and GitHub setup instructions.

## Run instructions
1. Open this folder in VS Code or upload it to Google Colab.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Student_Performance_Analysis.ipynb`.
4. Run the notebook cells from top to bottom.
5. The notebook saves `student_data.csv` and the five graph PNG files in the working directory. In this project folder, the supplied graph copies are also in `graphs/`.

## Git and GitHub information

**Repository name:** `Student_Performance_Analysis`

**Instructor collaborator email:** `malaikarajpoot523@gmail.com`

After creating the GitHub repository, connect and push your local project using the commands in the assignment instructions supplied with this project (see the Git command guide in the chat response). Do not put passwords, personal access tokens, or other secrets in project files.

After pushing, copy your repository URL into the first page of the assignment and your final submission.


## Project folder structure

```text
Student_Performance_Analysis/
│
├── main.py
├── student_data.csv
├── requirements.txt
├── README.md
├── .gitignore
│
├── outputs/
│   ├── line_chart.png
│   ├── vertical_bar_chart.png
│   ├── horizontal_bar_chart.png
│   ├── scatter_plot.png
│   ├── histogram.png
│   └── dataset_analysis.txt
│
└── screenshots/
    └── (Add your genuine assignment screenshots here)
```

## Important
This assignment prepares data for a future machine-learning task. It does not fit or train a model.
