# ResInsight

A web application that reads a **PDF resume** and extracts its key information with a **named entity recognition (NER)** model.

## How it works

1. The user uploads a PDF resume.
2. PyMuPDF extracts the text.
3. A spaCy NER model finds the entities.
4. The page shows them by category and highlights the missing ones, without reloading (Turbo).

## Tech stack

Python, Flask, Turbo-Flask, spaCy, PyMuPDF, Tailwind CSS, Flowbite.

## Getting started

Requirements: Python 3.12+ and Node.js.

```bash
git clone https://github.com/mohamedamor002/ResInsight.git
cd ResInsight
pip install -r requirements.txt
npm install
npm run tailwind:build   # builds the CSS and keeps watching; use a second terminal
python app.py
```

The trained model is **not included** in this repository. Place a spaCy NER model in `var/models/model` before uploading a resume.

## Project structure

```
├── app.py               # Flask routes
├── pdf_extraction.py    # PDF to text
├── parsing_model.py     # NER model and entity grouping
├── templates/           # HTML pages
└── static/              # images and styles
```
