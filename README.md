# ML-Inspector

An interactive Streamlit application for inspecting machine-learning models, evaluating performance, and exploring model-governance signals.

## Features

- Upload and inspect tabular CSV datasets.
- Clean and prepare data for model training.
- Train and evaluate supported regression and classification models.
- Explore performance metrics and visualizations.
- Review governance-related indicators and ask questions about the current analysis using Gemini.

## Tech stack

- Python
- Streamlit and Streamlit Option Menu
- pandas, NumPy, scikit-learn
- Plotly
- Google Gen AI SDK (Gemini)

## Run locally

Python 3.10 or newer is recommended.

1. Clone the repository:

   ```bash
   git clone https://github.com/anusrinarain/ML-Inspector.git
   cd ML-Inspector
   ```

2. Create and activate a virtual environment.

   **Windows PowerShell**
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS / Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. Configure Gemini (optional, for AI-assisted explanations).

   Create `.streamlit/secrets.toml`:

   ```toml
   GEMINI_API_KEY = "your_api_key"
   ```

   Get an API key from [Google AI Studio](https://aistudio.google.com/app/apikey). Never commit this file or share your key. You can optionally set `GEMINI_MODEL` as an environment variable; the default is `gemini-2.5-flash`.

5. Start the app:

   ```bash
   streamlit run final_application.py
   ```

## Deploy on Streamlit Community Cloud

1. Push this repository to your GitHub account.
2. In Streamlit Community Cloud, create a new app and select this repository, the `main` branch, and `final_application.py` as the entry point.
3. Add your `GEMINI_API_KEY` in the app's Secrets settings (and optionally `GEMINI_MODEL`).
4. Deploy and test the live app.

## Data and privacy

Uploaded datasets and trained models are held in the active Streamlit session. This hosted-ready version does not write a shared session snapshot to the server filesystem, because a shared file could expose one visitor's uploaded data or model to another visitor. Do not upload confidential, personal, or sensitive datasets to a public deployment.

## Project status

This repository is being prepared for public portfolio use. Validate the app locally and review the deployment configuration before sharing the live URL.
