# COVID-19 Data App

A web app for exploring COVID-19 figures by country. It is for logged-in users who want to search, chart, manage and ask questions about the data.

**Data:** disease.sh, https://disease.sh/v3/covid-19/countries

## Features

- Register and log in, with passwords hashed using bcrypt
- Search and sort the data
- Dashboard with figures, charts and filters
- Add, edit and delete rows
- Ask an AI questions about a summary of the data

## Installation

You need Python and Git. These commands are for Windows PowerShell.

```
git clone https://github.com/KN-Alboury/CST1510_CW2.git
cd CST1510_CW2
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

## Run

```
python fetch_data.py
python load_data.py
streamlit run main.py
```

Register an account on the home page, then log in. Running `load_data.py` again replaces the data, including any changes made in the app.

## Project structure

| File or folder | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py` | login and registration |
| `pages/` | Data, Dashboard, Manage and Ask AI pages |
| `app_model/` | database, users, data, login state and AI code |
| `tests/` | automatic tests |
| `DATA/` | saved data and local database |

## Testing

```
python -m pytest
```

The tests use a temporary database and a fake AI client, so they need no API key or internet connection.
