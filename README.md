# Clinical Trial Analytics Dashboard

Explore a sample trial dataset in Streamlit. The dashboard summarizes patient counts, recovery, age and adverse events. It also includes distribution plots, treatment comparisons and exploratory machine learning.


## Run locally

From the repository root, in a fresh Python environment, run

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## First review

1. Start with the default data. Inspect the rows and column names before trying the CSV uploader.
2. Check the patient total against the row count and look for repeated records before interpreting percentages.
3. Compare age, severity and treatment distributions. Differences between groups can affect the observed recovery rate.
4. Use the database controls only with fictional data. Saving records can persist them beyond the session.

This is an educational dashboard. Group summaries cannot establish treatment effects and model predictions have not been clinically validated.
