# Customer Churn Prediction Project

## Project Overview
This project focuses on predicting customer churn for a telecom service provider using BERT models and LLM-based analysis. The project includes binary classification, customer profile analysis, sentiment analysis, and natural language generation.

## Repository Structure

```
Customer_Churn_Project/
├── clean_data/              # Processed and cleaned datasets
│   ├── clean_data.csv
│   ├── clean_data_text_generation.csv
│   ├── Dataset1/            # First dataset with narratives and sentiment analysis
│   ├── Dataset2/            # Second dataset with narratives and sentiment analysis
│   └── Dataset3/            # Third dataset with narratives and sentiment analysis
├── raw_data/                # Original dataset
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── metadata.txt
├── results/                 # Output results and visualizations
├── src/                     # Source code and notebooks
│   ├── Project_Customer_Churn.ipynb
│   ├── Project_Customer_Narratives.ipynb
│   ├── Project_Customer_Narratives_shared.ipynb
│   ├── Project_GenerateSummary.ipynb
│   ├── Project_GenerateSummary_shared.ipynb
│   ├── Customer_Profile_Analysis.ipynb
│   ├── data_science_project.ipynb
│   └── normal_language.ipynb
└── Project_Churn_5530.docx  # Project documentation

```

## Key Tasks Completed

1. **BERT Model Training**: Two BERT models trained on three datasets for churn prediction
2. **Customer Profile Analysis**: Analysis of customer demographics and behavior patterns
3. **Sentiment Analysis**: LLM-based sentiment extraction from customer interactions
4. **Natural Language Generation**: Human-readable summaries of customer journeys and risk factors
5. **Visualizations**: Impact analysis of features on churn prediction

## Datasets

- **Dataset 1**: Full dataset with all features
- **Dataset 2**: Reduced feature set
- **Dataset 3**: Narrowest feature set (used for visualizations)

## Model Performance

See individual notebooks for detailed performance metrics including:
- Accuracy
- Precision
- Recall
- Execution time benchmarks

## Notes

- Notebooks with "_shared" suffix are versions from the shared group collaboration folder
- All datasets include sentiment analysis results using both hybrid and zero-classification methods

