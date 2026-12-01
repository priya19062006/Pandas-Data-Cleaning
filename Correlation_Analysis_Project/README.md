# Correlation Analysis – Student Performance

## Project description
This beginner-friendly Python project performs Pearson correlation analysis on a sample student performance dataset. The target variable is `Exam_Score`. The project calculates the relationship between exam scores and five possible factors, identifies the top three factors by absolute correlation, and creates visualizations.

## Dataset
- File: `student_performance.csv`
- Rows: 80
- Columns: 6
- Input factors: `Study_Hours`, `Attendance_Percent`, `Previous_Test_Score`, `Sleep_Hours`, `Revision_Hours`
- Target: `Exam_Score`

The data is synthetic (created for learning and demonstration), not collected from real students.

## Libraries used
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Methodology
1. Load the CSV file with Pandas.
2. Inspect the first five rows, dataset shape, data types, missing values, and descriptive statistics.
3. Calculate the Pearson correlation matrix.
4. Display the matrix as a heatmap.
5. Calculate each factor's correlation with `Exam_Score`.
6. Rank factors by the absolute value of their correlation.
7. Plot the correlation of all factors with the target variable.

## Findings from this generated dataset
The top three factors, calculated from the actual CSV file, are:

1. **Study_Hours** — Pearson correlation: **0.511**
2. **Previous_Test_Score** — Pearson correlation: **0.363**
3. **Revision_Hours** — Pearson correlation: **0.194**

A positive value indicates that higher values of the factor tend to be associated with higher exam scores in this sample. The closer the absolute value is to 1, the stronger the linear association.

## Important limitation
**Correlation does not prove causation.** These results show associations only; they do not prove that a factor causes a change in exam score. The dataset is synthetic and should not be treated as real-world educational evidence.

## Project files
- `Correlation_Analysis.ipynb` – executed Jupyter Notebook with code, outputs, charts, and explanations.
- `student_performance.csv` – sample dataset (80 rows).
- `correlation_heatmap.png` – Pearson correlation heatmap.
- `top_3_factors.png` – bar chart of every factor's correlation with `Exam_Score`.
- `README.md` – project overview and instructions.

## How to run the project
1. Install Python 3.
2. Open a terminal or command prompt in this project folder.
3. (Optional but recommended) Create and activate a virtual environment.
4. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `Correlation_Analysis.ipynb` and run the cells from top to bottom. Keep `student_performance.csv` in the same folder as the notebook.

Alternatively, upload the notebook and CSV to Google Colab. In Colab, upload `student_performance.csv` when prompted or place it in the same working directory before running the notebook.

## Upload to a public GitHub repository
1. Sign in to [GitHub](https://github.com/) or create a free account.
2. Click the **+** icon (top-right) and choose **New repository**.
3. Enter a repository name, for example `student-performance-correlation-analysis`.
4. Add a short description such as `Beginner Python project for Pearson correlation analysis of student performance`.
5. Select **Public**.
6. Click **Create repository**.
7. On the new repository page, choose **Add file → Upload files**.
8. Upload all five project files: the notebook, CSV, two PNG images, and README.
9. Scroll down, enter a commit message such as `Add student performance correlation analysis project`, and click **Commit changes**.
10. Open the uploaded notebook in GitHub to show the code and saved outputs. Copy the repository URL from your browser to share with your teacher.

### Share a Google Colab link
1. Go to [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and upload `Correlation_Analysis.ipynb`.
3. Upload `student_performance.csv` into the Colab session using the Files panel, or use the upload code if the notebook cannot find the CSV.
4. Run the notebook from top to bottom.
5. Click **Share**, set general access as needed (for example, anyone with the link can view), and copy the link.

**Submission tip:** A public GitHub repository link is usually convenient because it can contain the notebook, dataset, charts, and README together.
