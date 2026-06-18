# Lost Property Register

A simple Flask web app for a school office to record lost property items.
Built with Flask, HTML, CSS and SQLite.

## Features
- Home page with a form to add a lost item
- Saves items into an SQLite database
- Displays all recorded lost property in a table

## Run locally
```bash
python -m venv venv
venv/Scripts/activate      # Windows (Git Bash)
pip install flask
python app.py
```
Then open http://127.0.0.1:5000 in a browser (the database is created
automatically on first run).

## Project structure
```
lost_property_register/
├── app.py              # Flask routes (/, /add, /items) + database setup
├── templates/
│   ├── index.html      # Home page with the add-item form
│   └── items.html      # Table of all recorded items
└── static/
    └── style.css       # Styling
```

> Note: `lost_property.db` is created automatically by the app and is
> git-ignored, so it is not stored in the repository.
