# Online Course Completion Prediction

An end-to-end Machine Learning and BI workflow that predicts student course completion in Google Colab, exports predictions to Google Sheets, and feeds them into Power BI for visualization.

## Power BI Dashboard

![Power BI Dashboard](images/powerbi_dashboard.jpg)

## Workflow
1. **Data Generation & ML Modeling (Google Colab)**:
   - Generates a synthetic dataset of 200 students (`hours_spent`, `lessons_completed`, `quizzes_passed`).
   - Trains a `LogisticRegression` model (`scikit-learn`) to predict `predicted_completion` and `completion_probability`.
2. **Google Sheets Export**:
   - Authenticates via `google.colab.auth` and writes the predictions DataFrame to a Google Sheet named `Online_Course_Completion_Predictions` using `gspread`.
3. **Power BI Visualization**:
   - Connects Power BI to the generated Google Sheet link to visualize completion predictions, KPIs (`5,356.06` total hours spent, `134` completed, `968` quizzes passed, `26.78` average hours spent), and student engagement trends.

## Files
- `online_course_completion_Hrithick_V.ipynb` — Google Colab notebook containing the full ML pipeline and Google Sheets export.
- `Online_course_prediction.pbix` — Power BI Desktop report file for the dashboard visualization.
- `prompt.txt` — CO-STAR formatted prompt used to create this project.
- `images/powerbi_dashboard.jpg` — Power BI dashboard visualization screenshot.
