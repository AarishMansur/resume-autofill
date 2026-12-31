# Resume Autofill

A small FastAPI demo that reads a candidate's PDF resume, extracts structured details with Google Gemini, and pre-fills an application form for review.

## Features

- Upload a PDF resume (up to 2 MB) and autofill the form with HTMX.
- Extracts name, contact details, education, CGPA, skills, location, and profile links.
- Extracts clickable hyperlink annotations from PDFs so links hidden behind labels like "Portfolio" or "GitHub" are still picked up.
- Normalizes bare domains (`linkedin.com/in/...`) to `https://` and rejects non-URL labels.
- Normalizes CGPA values such as `8 /10` to `8` for the "CGPA out of 10" field.
- Highlights autofilled fields so the user can review them before submitting.

## Requirements

- Python 3.10+
- A Google Gemini API key

Packages are listed in `requirement.txt`.

## Setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirement.txt
   ```

3. Create a `.env` file in the project root:

   ```env
   GEMINI_API_KEY=your_api_key_here
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```

   `GEMINI_MODEL` is optional and defaults to `gemini-3.5-flash-lite`.

## Run

```bash
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000`.

## How It Works

- `GET /` renders the upload page and form.
- `POST /parse` reads the PDF text and hyperlink annotations, sends the text to Gemini for structured extraction, normalizes links and CGPA, then returns the autofilled form.
- `POST /submit` is a demo-only endpoint that shows a confirmation message without saving data.

Scanned/image-only PDFs are not supported because no text can be extracted.

## Project Structure

```text
main.py               FastAPI app, PDF parsing, Gemini extraction, URL/CGPA normalization
templates/index.html  Upload page
templates/form.html   Autofill form partial
requirement.txt       Python dependencies
```
