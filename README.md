# Online Course Completion Prediction

An end-to-end Machine Learning and BI workflow that predicts student course completion in Google Colab, exports predictions to Google Sheets, and feeds them into Power BI for visualization.

## Workflow
1. **Data Generation & ML Modeling (Google Colab)**:
   - Generates a synthetic dataset of 200 students (`hours_spent`, `lessons_completed`, `quizzes_passed`).
   - Trains a `LogisticRegression` model (`scikit-learn`) to predict `predicted_completion` and `completion_probability`.
2. **Google Sheets Export**:
   - Authenticates via `google.colab.auth` and writes the predictions DataFrame to a Google Sheet named `Online_Course_Completion_Predictions` using `gspread`.
3. **Power BI Visualization**:
   - Connects Power BI to the generated Google Sheet link to visualize completion predictions and student engagement metrics.

## Files
- `online_course_completion_Hrithick_V.ipynb` — Google Colab notebook containing the full ML pipeline and Google Sheets export.
- `prompt.txt` — Prompt used to create this project.
