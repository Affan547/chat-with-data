# Chat With Your Data — GenAI + Pandas Tool

A Python-based AI tool that lets users ask questions about any CSV dataset in plain English.

## How it works
- User types a natural language question
- Google Gemini generates the appropriate pandas code
- Code runs on real data — AI never guesses numbers
- Result is explained in plain English

## Tech Used
- Python
- Pandas
- Google Gemini API
- Jupyter Notebook

## Setup
1. Install libraries: `pip install google-generativeai pandas`
2. Set API key: `set GOOGLE_API_KEY=your-key-here`
3. Run `chat_with_data.ipynb` in Jupyter
