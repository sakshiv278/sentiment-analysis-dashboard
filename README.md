# Sentiment Analysis Dashboard
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Natural Language Processing](https://img.shields.io/badge/NLP-755034?style=for-the-badge)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-blue?style=for-the-badge)

## Overview
This project presents a lightweight Streamlit dashboard designed for real-time sentiment analysis of review text. Utilizing a lexicon-based model, it efficiently classifies input text as positive, negative, or neutral, and visualizes the overall sentiment distribution. The dashboard prioritizes simplicity and minimal dependencies, making it an accessible tool for quick sentiment insights without complex setup.

## Features
*   **Intuitive User Interface**: A clean Streamlit interface for easy interaction.
*   **Real-time Sentiment Classification**: Instantly analyzes user-inputted review text.
*   **CSV Upload Support**: Allows for bulk sentiment analysis by uploading a `.csv` file containing reviews.
*   **Lexicon-Based Model**: Employs a robust, rule-based lexicon approach for sentiment scoring, avoiding heavy machine learning dependencies.
*   **Interactive Visualizations**: Displays sentiment distribution through clear charts (e.g., pie chart, bar chart) for quick data insights.
*   **Lightweight & Efficient**: Designed with minimal external libraries for fast performance and easy deployment.

## Tech Stack
| Technology         | Description                                                      |
| :----------------- | :--------------------------------------------------------------- |
| **Python**         | Core programming language for the application logic and scripting. |
| **Streamlit**      | Framework for building and deploying interactive web dashboards.   |
| **Pandas**         | Utilized for efficient data manipulation and analysis, especially for CSV handling. |
| **NLP**            | Core discipline applied for text understanding and sentiment extraction. |
| **Data Analysis**  | Methods used to process, interpret, and visualize insights from review data. |

## Installation
To get this project up and running on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/sentiment-analysis-dashboard.git
    cd sentiment-analysis-dashboard
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    # On Windows
    venv\Scripts\activate
    # On macOS/Linux
    source venv/bin/activate
    ```

3.  **Install the required dependencies:**
    This project relies on `streamlit` and `pandas`. Ensure your `requirements.txt` includes these.
    ```bash
    pip install -r requirements.txt
    ```

## Usage
Once the dependencies are installed, you can run the Streamlit application:

1.  **Run the Streamlit application:**
    ```bash
    streamlit run app.py
    ```

2.  Your browser should automatically open to the Streamlit dashboard (usually `http://localhost:8501`).

3.  **Interact with the dashboard:**
    *   Enter review text directly into the text area for instant sentiment analysis.
    *   Upload a `.csv` file (like `sample_reviews.csv`) containing a column of reviews for batch analysis.
    *   Observe the sentiment classification results and the visualized distribution of sentiments.

## Project Structure
sentiment-analysis-dashboard/
├── app.py                  # Main Streamlit application script
├── sentiment.py            # Contains the lexicon-based sentiment classification logic
├── sample_reviews.csv      # Example CSV file for batch sentiment analysis
├── test_sentiment.py       # Unit tests for the sentiment analysis module
└── requirements.txt        # Lists project dependencies (streamlit, pandas)

## Interview Q&A

1.  **Question:** "You chose a lexicon model for sentiment analysis rather than a more complex machine learning approach. Can you explain the reasoning behind this decision, especially for a production environment?"
    *   **Answer:** "The primary motivation was to build a lightweight, efficient dashboard with minimal dependencies, as stated in the project description. A lexicon model, while perhaps less nuanced than deep learning models, offers excellent interpretability, faster inference times, and significantly lower computational overhead, making it ideal for quick insights and resource-constrained environments. For a production environment, this choice would depend on the specific accuracy requirements and the nature of the data. If high precision on very domain-specific or ambiguous text was critical, I'd consider fine-tuning a BERT-like model. However, for general review sentiment where rapid feedback is key and 'good enough' accuracy suffices, a well-tuned lexicon can be surprisingly effective and much easier to maintain and explain."

2.  **Question:** "How would you approach improving or extending this dashboard's capabilities, especially concerning the sentiment model or data handling?"
    *   **Answer:** "There are several directions for improvement. For the sentiment model, I would explore incorporating domain-specific lexicons or combining the lexicon approach with a simpler machine learning model like Naive Bayes or Logistic Regression for better generalization. I'd also consider adding an 'intensity' score beyond just positive/negative/neutral. Regarding data handling, I'd implement robust error handling for malformed CSVs, allow users to specify the review column, and potentially add functionality for filtering reviews by sentiment. For the dashboard itself, adding a historical analysis view, allowing sentiment comparison between different datasets, or integrating with a database for storing analyzed reviews would be valuable extensions."

3.  **Question:** "What is the purpose of `sample_reviews.csv` in this project, and how would you ensure the quality of your input data for sentiment analysis?"
    *   **Answer:** "`sample_reviews.csv` serves as a quick way to demonstrate the dashboard's batch processing capability and provides immediate test data for users without requiring them to prepare their own. It ensures that the dashboard can be run and tested straight out of the box. To ensure input data quality for sentiment analysis, I'd implement pre-processing steps like lowercasing, removing punctuation, stop words, and special characters. For more advanced scenarios, I'd also consider handling negation (e.g., 'not good' vs 'good'), stemming/lemmatization, and perhaps detecting and flagging irrelevant or spammy reviews before feeding them to the sentiment model. The dashboard could also include a data quality check display, informing the user about potential issues in their uploaded data."

## License
This project is open-source and available under the MIT License.
