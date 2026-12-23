# Book Recommendation System

A machine learning-based web application that recommends books based on a user's selected book.

## Features

- View popular books.
- Search for a book by title.
- Get 5 similar book recommendations.
- View book titles, authors and cover images.

## Technologies Used

- Python
- Flask
- Pandas
- NumPy
- HTML
- Bootstrap
- Pickle

## Project Structure

```text
Book-Recommendation-System/
│
├── app.py
├── books.pkl
├── df.pkl
├── popular.pkl
├── similarity_score.pkl
├── requirements.txt
├── templates/
│   ├── index.html
│   └── recommend.html
└── .gitignore
```

## Installation and Setup

1. Clone the repository.
2. Create a virtual environment:

```bash
python -m venv venv
```

3. Activate the environment:

```bash
venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Run the application:

```bash
python app.py
```

6. Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## How It Works

The application uses preprocessed book datasets and a precomputed similarity matrix to find and recommend similar books based on the selected title.

## Acknowledgement

This project is based on an existing Book Recommendation System. Original source: Jaikumar2406/book-recommendation-system.

The application was cloned, tested and set up locally for learning and further development.