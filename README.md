# NLP Internship — Task 01: Text Preprocessing

This repository contains a Jupyter Notebook demonstrating a reusable text preprocessing pipeline for messy English text.

## Contents
- `Task_01_Text_Preprocessing.ipynb` — complete notebook with examples, implementation, validation and design notes.
- `requirements.txt` — Python dependencies.

## Run locally
1. Clone/download this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `Task_01_Text_Preprocessing.ipynb` and run all cells.

## Features
- URL and simple HTML tag removal
- Whitespace normalization
- Regex-based tokenization
- Optional lowercasing
- Optional stopword removal
- Negation preservation (`not`, `never`, `don't`, `can't`, etc.)
- Optional number removal
- Before/after examples and basic validation

## Notes
This is a lightweight English-language baseline. It intentionally retains negations and numbers by default because they can be meaningful for sentiment, classification, technical support and product-review data.
