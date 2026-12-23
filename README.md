<p align="center"><img src="assets/cover.png" alt="ENADE 2023 dashboard" width="100%"/></p>

# Dashboard ENADE 2023

Interactive dashboard of the **ENADE 2023** higher-education quality indicators published by INEP (Brazil), built with Dash and Plotly.

## Features

- Filter all charts by state (UF).
- **Average ENADE score by course area:** horizontal bar chart of the mean continuous ENADE concept (Conceito Enade Contínuo) for each evaluation area.
- **General education x specific knowledge:** scatter plot of the standardized scores (Nota Padronizada FG x CE).

## Data

`conceito_enade_2023.xlsx`, sheet `PLANILHA_ENADE`, from INEP's public ENADE 2023 results.

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

Then open http://localhost:8050. Set the `PORT` environment variable to use another port.

## Tech

Python · Pandas · Dash · Plotly · openpyxl

Project for the course *Tópicos Avançados 2* (Computer Science, UNIR).
