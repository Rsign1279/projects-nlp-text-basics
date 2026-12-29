# NLP text basics (Projects copy)

Stemming, lemmatisation and vectorisation with NLTK.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Rsign1279/projects-nlp-text-basics.git
cd projects-nlp-text-basics
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook Lemmatization.ipynb
jupyter notebook Stemming.ipynb
jupyter notebook Vectorization.ipynb
```

## Notes

- NLTK data is downloaded by `nltk.download(...)`; see the `nltk-data` repo for details.

## Files

- `Lemmatization.ipynb`
- `Stemming.ipynb`
- `Vectorization.ipynb`
