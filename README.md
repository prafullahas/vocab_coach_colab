# Personal Vocabulary Growth Coach

An NLP-powered vocabulary learning system that identifies unfamiliar words from user-provided text, retrieves their meanings, generates adaptive quizzes, tracks learning performance, and schedules words for future review.

## Features

* **NLP Vocabulary Extraction** — Uses spaCy for tokenization, lemmatization, stop-word removal, and part-of-speech filtering.
* **Dictionary Enrichment** — Retrieves word definitions and examples using the Dictionary API.
* **Semantic Similarity** — Uses Sentence Transformers to generate embeddings and identify semantically related vocabulary.
* **Adaptive Quizzes** — Generates multiple-choice vocabulary quizzes based on the learner's vocabulary and performance.
* **Spaced Repetition** — Adjusts review intervals based on quiz performance and maintains learner progress.
* **Progress Tracking** — Stores attempts, accuracy, streaks, difficulty, and review schedules using SQLite.
* **Learning Analytics** — Visualizes vocabulary performance using Matplotlib.

## How It Works

```text
User Text
    ↓
spaCy NLP Processing
    ↓
Vocabulary Extraction
    ↓
Dictionary API
    ↓
Learner Database
    ↓
Semantic Similarity + Adaptive Quiz
    ↓
Performance Tracking
    ↓
Spaced Repetition
```

## Tech Stack

* **Python**
* **spaCy** — NLP preprocessing
* **Sentence Transformers** — Semantic embeddings
* **scikit-learn** — Cosine similarity
* **SQLite** — Learner progress storage
* **Dictionary API** — Definitions and examples
* **Pandas / NumPy** — Data processing
* **Matplotlib** — Learning analytics
* **Jupyter Notebook / Google Colab**

## Project Structure

```text
vocab_coach_colab/
│
├── vocab_coach.ipynb
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prafullahas/vocab_coach_colab.git
cd vocab_coach_colab
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 3. Run the notebook

Open:

```text
vocab_coach.ipynb
```

The notebook can be run locally using Jupyter or directly in Google Colab.

## Example

The system can analyze a passage such as:

```text
The magnificent cathedral was constructed during the medieval era.
```

It extracts meaningful vocabulary, retrieves definitions, stores unfamiliar words, and makes them available for future practice.

As the learner completes quizzes, the system tracks performance and adjusts future review intervals.

## Future Improvements

* Add a user-facing web interface
* Improve difficulty estimation using learner history
* Add richer semantic vocabulary recommendations
* Support larger vocabulary datasets
* Add more detailed learning analytics
* Evaluate vocabulary recommendations and quiz performance quantitatively


[GitHub](https://github.com/prafullahas)

