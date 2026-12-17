# AI Evaluation Framework

## Overview
A Python-based AI Evaluation Framework developed as part of the Megsyra Solutions internship.

The framework evaluates AI-generated responses, tests prompts, and checks for incorrect or unsupported information.

## Features
- AI response evaluation
- Prompt testing
- Relevance checking
- Accuracy checking
- Completeness evaluation
- Hallucination detection test
- Automatic JSON evaluation reports
- Gemini API integration
- Retry handling for temporary API errors

## Technologies
- Python
- Google Gemini API
- Google GenAI SDK
- Python-dotenv
- JSON

## Project Structure
```text
Task_5_AI_Evaluation/
├── ai_evaluation.py
├── README.md
├── requirements.txt
├── .gitignore
├── outputs/
│   └── evaluation_report.json
└── screenshots/
```

## Installation
```bash
python -m pip install -r requirements.txt
```

Configure `GEMINI_API_KEY` in the parent project's `.env` file.

## Run
```bash
python ai_evaluation.py
```

## Output
The framework generates `outputs/evaluation_report.json`.

Note: Gemini API availability can affect normal prompt tests. The controlled hallucination test checks a known incorrect answer independently.

## Author
Developed for the Megsyra Solutions Internship.