# CareerAI

CareerAI is a Flask app for guided learning, career planning, resume analysis, and AI-assisted study tools.

## Run locally

Requires Python 3.10 or later.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Set `GEMINI_API_KEY` in your environment or in a local `.env` file. `.env` is ignored by Git; never commit API keys.

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
python app.py
```

Open <http://127.0.0.1:5000/>.

## Deploy on Render

1. In Render, choose **New → Blueprint** and connect this repository.
2. Render reads `render.yaml` and creates the web service. Enter your Gemini API key when prompted.
3. Wait for the deploy to finish, then open the service URL.

GitHub Pages cannot run the Flask backend.