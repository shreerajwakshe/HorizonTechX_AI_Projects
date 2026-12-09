# HorizonTechX_AI_Projects

Artificial Intelligence Internship tasks - Horizon TechX

## Tasks

### Task 1: Language Translation Tool (`translator.py`)
A simple desktop app (Tkinter) where the user types text, selects the source and target language, and gets the translated text.

- Uses the `deep-translator` library (Google Translate)
- Auto detect for the source language
- Copy button to copy the translated text
- Clear button to reset both boxes

### Task 2: AI-Based FAQ Chatbot (`faq_chatbot.py`)
A chatbot that answers questions about the Horizon TechX internship.

- Text is cleaned using NLTK (lowercase, remove stop words, stemming)
- Questions are converted to TF-IDF vectors
- Cosine similarity finds the FAQ that matches the user's question best
- If no FAQ matches, the bot asks the user to contact Horizon TechX

## How to run

Install the libraries:

```
pip install -r requirements.txt
```

Run the tasks:

```
python translator.py
python faq_chatbot.py
```

The translation tool needs an internet connection.

## Libraries used

- tkinter
- deep-translator
- nltk
- scikit-learn
