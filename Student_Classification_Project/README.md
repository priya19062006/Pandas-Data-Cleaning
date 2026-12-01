# Student Performance Classification – Decision Tree

## Project objective
This beginner-level machine-learning project predicts whether a student will **Pass** or **Fail** using study hours, attendance, previous test score, and assignment score. It trains and evaluates a Decision Tree Classifier.

The dataset is synthetic and created for learning; it contains no real student records.

## Dataset
- File: `student_classification.csv`
- Rows: 160
- Columns: 5
- Features: `Study_Hours`, `Attendance_Percent`, `Previous_Test_Score`, `Assignment_Score`
- Target: `Result` (`Pass` or `Fail`)
- Class counts: {'Fail': 86, 'Pass': 74}

## Libraries
Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

## Methodology
1. Load the CSV and inspect the first rows, shape, data types, missing values, and duplicates.
2. Separate input features (X) and target (y).
3. Encode Pass/Fail labels with `LabelEncoder`.
4. Split into 80% training and 20% testing data using `random_state=42` and stratification.
5. Train `DecisionTreeClassifier(random_state=42, max_depth=4)`.
6. Predict test-set results and calculate evaluation metrics.
7. Create confusion matrix, metric comparison, and decision tree visualizations.

## Actual evaluation results
Precision and recall treat **Pass** as the positive class. Values below are calculated from actual model predictions on the held-out test set.

| Metric | Result |
|---|---:|
| Accuracy | 0.750 (75.0%) |
| Precision (Pass) | 0.818 (81.8%) |
| Recall (Pass) | 0.600 (60.0%) |

### Confusion matrix
Rows are actual labels and columns are predicted labels. Label order: Fail, Pass.

```text
[[15  2]
 [ 6  9]]
```

### Metric definitions
- **Accuracy:** proportion of all test examples predicted correctly.
- **Precision:** among students predicted as Pass, the fraction who actually passed.
- **Recall:** among students who actually passed, the fraction correctly identified as Pass.
- **Confusion matrix:** counts correct and incorrect predictions for each class.

## Conclusion
The Decision Tree achieved **75.0% accuracy**, **81.8% Pass precision**, and **60.0% Pass recall** on this test split. Consider all three metrics when judging the model. A high accuracy alone may hide poor performance on one class.

Evaluation results depend on the dataset, features, model settings, and train-test split. Because this dataset is synthetic, these scores are only for demonstration and are not evidence about real students.

## Files
- `Classification_Model.ipynb` – executed notebook with code, outputs, and explanations.
- `student_classification.csv` – sample dataset with 160 rows.
- `confusion_matrix.png` – confusion matrix heatmap.
- `metrics_comparison.png` – bar chart of accuracy, precision, and recall.
- `decision_tree.png` – trained Decision Tree visualization.
- `README.md` – project overview, methodology, results, and instructions.

## Run locally
1. Install Python 3.
2. Extract this ZIP and open a terminal in the project folder.
3. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `Classification_Model.ipynb` and run all cells. Keep the CSV in the same folder.

## Upload to a public GitHub repository
1. Sign in at [GitHub](https://github.com/).
2. Click **+ → New repository**.
3. Name it `student-performance-classification`.
4. Add a description such as `Beginner Decision Tree classification project for student performance`.
5. Select **Public** and click **Create repository**.
6. Choose **Add file → Upload files**.
7. Extract the ZIP on your computer and upload all six files.
8. Enter a commit message such as `Add student performance classification project`.
9. Click **Commit changes**.
10. Confirm all files appear in the repository and open the notebook to check its saved outputs.
11. Copy the repository URL from your browser and share it with your teacher.

## Share a Google Colab link
1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and upload `Classification_Model.ipynb`.
3. Upload `student_classification.csv` into the Colab session using the Files panel.
4. Run all cells from top to bottom.
5. Click **Share** and set access to **Anyone with the link – Viewer**, if permitted.
6. Copy and share the link.

## GitHub repository structure

```text
student-performance-classification/
├── Classification_Model.ipynb
├── student_classification.csv
├── confusion_matrix.png
├── metrics_comparison.png
├── decision_tree.png
└── README.md
```
