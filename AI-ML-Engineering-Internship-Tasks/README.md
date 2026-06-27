# AI/ML Engineering Internship Tasks

DevelopersHub Corporation — AI/ML Engineering Internship submissions.

5 of 6 tasks completed (minimum required: 3).

## Tasks

| # | Task | Models / Approach | Folder |
|---|------|--------------------|--------|
| 1 | Iris Dataset Exploration & Visualization | EDA, pairplot, boxplots, correlation heatmap | [`task1-iris-dataset-exploration/`](./task1-iris-dataset-exploration) |
| 2 | Stock Price Prediction (AAPL) | Linear Regression, Random Forest | [`task2-stock-price-prediction/`](./task2-stock-price-prediction) |
| 3 | Heart Disease Prediction | Logistic Regression, Decision Tree | [`task3-heart-disease-prediction/`](./task3-heart-disease-prediction) |
| 4 | General Health Query Chatbot | Mistral-7B-Instruct (HF API) + prompt engineering + safety filters | [`task4-health-query-chatbot/`](./task4-health-query-chatbot) |
| 5 | Mental Health Support Chatbot | Fine-tuned DistilGPT2 on EmpatheticDialogues | [`task5-mental-health-chatbot/`](./task5-mental-health-chatbot) |

## Structure

Each folder contains the task's Jupyter notebook and a task-specific README with objective, dataset, model, and results.

## Setup

Each notebook lists its own dependencies. Most run in Google Colab or Jupyter with standard data-science libraries (`pandas`, `scikit-learn`, `matplotlib`, `seaborn`). Tasks 4 and 5 additionally require Hugging Face libraries (`transformers`, `datasets`) and, for Task 4, a free Hugging Face API token (set as an environment variable — see that task's README).
