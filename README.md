# COVID-19 Data App

A web app for exploring COVID-19 figures by country. It is for logged-in users who want to search, chart and ask questions about the data.

**Data:** disease.sh, https://disease.sh/v3/covid-19/countries

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and add your key. Never upload that file.

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | database, users, data, login and AI code |