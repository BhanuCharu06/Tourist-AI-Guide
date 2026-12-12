# Tourist AI Guide (CATC)

A prototype AI travel and emergency assistant. The uploaded project currently contains two Jupyter/Google Colab notebooks, an emergency-intent dataset, and trained TF-IDF / Logistic Regression artifacts.

## Project structure

```text
Tourist_AI_Guide/
├── data/
│   └── emergency_dataset.csv
├── models/
│   ├── emergency_intent_model.pkl
│   └── tfidf_vectorizer.pkl
├── notebooks/
│   ├── 01_emergency_intent_model.ipynb
│   └── 02_tourist_ai_assistant.ipynb
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Current functionality represented in the notebooks

- Emergency message intent classification using TF-IDF features and Logistic Regression.
- Seven emergency/help categories represented in the notebook: medical emergency, police report, lost item, fire, embassy help, transport issue, and general help.
- Nearby service lookup through Geoapify using browser-provided location coordinates.
- A Gemini-powered conversational travel assistant, including image-based landmark identification.
- Text-to-speech responses using gTTS.

## Setup

The notebooks were authored for Google Colab. Upload/clone this repository into your Colab environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Create a local `.env` file using `.env.example` as a template and add your own API credentials. **Never commit `.env` or paste API keys into notebook cells.** In Colab, use Colab Secrets or environment variables instead. The notebooks now read `GEOAPIFY_API_KEY` and `GEMINI_API_KEY` from the environment; configure those variables before running the relevant cells.

The notebooks still contain Google Colab-specific imports and Drive paths from the original workflow. They are cleaned for publication (credentials and saved outputs removed), but have not been fully refactored or execution-tested outside the original Colab setup.

## Model and dataset

`data/emergency_dataset.csv` contains the labelled emergency-message examples. The notebooks train a TF-IDF + Logistic Regression classifier and save the model and vectorizer in `models/`. The saved `.pkl` files are Python joblib/pickle artifacts; load only artifacts from a source you trust.

The training notebook's saved evaluation output reported approximately **83.3% accuracy** on its random holdout split. This is an early prototype result on a small dataset, not evidence of production-grade emergency detection. Test on diverse, unseen messages and evaluate per-class precision/recall before relying on it.

## Important limitations

- This is a student prototype, not a certified emergency-response system. It must not replace emergency services or human judgement.
- Verify emergency contact numbers and nearby-service categories against current official sources before use.
- Location access requires user permission and a supported browser/Colab context.
- API access requires valid user-supplied credentials and may incur provider limits or costs.
- The current notebooks include experimental Colab interaction code and should be refactored into reusable Python modules / an application before deployment.

## Suggested next improvements

1. Move reusable functions into `src/` modules and keep notebooks for experiments/demo only.
2. Add automated tests for text cleaning, intent prediction, and API error handling.
3. Add a proper train/validation/test workflow and confusion-matrix visualisation.
4. Add a clear app entry point and screenshots/demo once the application interface is ready.
5. Document exact API setup and supported languages, and verify emergency information.
