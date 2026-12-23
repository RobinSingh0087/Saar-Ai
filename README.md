# Saar AI

A text summarizer web app. *Saar* (सार) means essence in Hindi.

## Features
- Summarizes text and conversations with a T5 model
- FastAPI backend with a simple web interface

## Tech stack
Python, FastAPI, PyTorch, Hugging Face Transformers, HTML, CSS, JavaScript

## Project structure
```
app.py                 # FastAPI server and summarization logic
index.html             # Web interface
requirements.txt       # Dependencies
saved_summary_model/   # Model and tokenizer files
```

## Run locally
```
git lfs install
git clone https://github.com/RobinSingh0087/Saar-Ai.git
cd Saar-Ai
pip install -r requirements.txt
python -m uvicorn app:app --port 8000
```
Then open http://127.0.0.1:8000

## Limitations
Input longer than 512 tokens is cut off.