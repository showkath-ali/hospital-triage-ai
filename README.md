# Hospital Triage AI

A web application exploring reinforcement-learning agents for patient triage and ward management, with an optional Claude-powered language layer for interpreting patient descriptions and explaining agent outcomes.

## What it does

- **Single-patient triage:** a Deep Q-Network (DQN) selects interventions for patients across five severity states.
- **Ward coordination:** a Q-learning supervisor observes three triage agents and can override an agent during a ward crisis.
- **Language assistance:** Claude can extract vitals from natural-language descriptions and generate explanations and ward reports. The language model does not choose the reinforcement-learning agents' actions.
- **Interactive dashboard:** view patient and ward states, actions, Q-values, and episode rewards in the React frontend.

This project is an educational prototype, not a medical device or a substitute for clinical judgment.

## Repository layout

- `backend/agents/` — triage, supervisor, and language agents
- `backend/api/` — FastAPI application
- `backend/models/` — DQN and Q-table implementations, with saved model data
- `backend/training/` — agent training scripts
- `backend/utils/` — state mapping helpers
- `frontend/` — React and Vite application

## Run locally

Requirements: Python and Node.js 22 or later.

1. Install the Python dependencies from the repository root:

   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. To enable language features, create a root-level `.env` file and set your Anthropic API key:

   ```dotenv
   ANTHROPIC_API_KEY=your_anthropic_api_key
   ```

   Without a valid key, avoid actions that request Claude-generated text.

3. Start the API from the repository root:

   ```bash
   cd backend/api
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

4. In another terminal, start the frontend:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   The frontend uses `http://localhost:8000` by default. To use another API address, set `VITE_API_URL` in a frontend environment file.

## Training

With the Python virtual environment active and from the repository root, run:

```bash
python backend/training/train_triage.py
python backend/training/train_supervisor.py
```

## Credits and project history

**Created by Nandhu Sreedevi Kumar, with contributions from Showkath Ali.** This public copy is shared with Nandhu's permission. The original project is [Nsk246/redesigned-funicular](https://github.com/Nsk246/redesigned-funicular); its Git history is retained here to preserve the original development attribution.
