# OUAI — Wardrobe Organizer & Outfit Shuffler

Desktop application built with Python, Tkinter, MySQL, and Pillow to organize clothing items and generate outfit combinations. (Also includes a Next.js web frontend in `frontend/`.)

## Features

- **User Accounts**: Sign up and log in with hashed passwords stored in MySQL.
- **Wardrobe Uploader**: Save image paths for **Tops**, **Bottoms**, and **Shoes** per user.
- **Outfit Shuffler**: Randomly pairs a top, bottom, and shoes from the user's saved items and displays them in the UI.

## Directory Layout

```text
OUAI-wardrobe-manager/
├── main.py            # Desktop Tkinter app
├── import mysql.py    # Database initialization helper
├── SQL MAIN.txt       # MySQL schema (USER and WARDROBE_ITEM tables)
├── mainlogo.ico       # Application icon
├── frontend/          # Next.js web version
└── *.jpeg             # Sample clothing images
```

## Setup & Run (Desktop App)

Prerequisites: Python 3, MySQL Server.

1. Initialize the database using [`SQL MAIN.txt`](./SQL%20MAIN.txt) (`OUAI` database with `USER` and `WARDROBE_ITEM` tables).
2. Install Python dependencies:
   ```bash
   pip install mysql-connector-python pillow
   ```
3. Set database environment variables (`DB_PASSWORD` is required):
   ```bash
   export DB_HOST="localhost"
   export DB_USER="root"
   export DB_PASSWORD="your_mysql_password"
   export DB_NAME="ouai"
   ```
4. Launch the app:
   ```bash
   python main.py
   ```
