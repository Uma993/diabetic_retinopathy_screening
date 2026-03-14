# Project Setup Guide

This guide walks you through setting up the full Diabetic Retinopathy (DR) Grading System: ML model, backend API, and frontend web app.

## Prerequisites

- Python 3.9+ installed and on your PATH
- Node.js (LTS) and npm installed
- Git (optional, but recommended)

Work from the project root:

```bash
cd dr-grading-system
```

## 1. Set Up the ML Model

```bash
cd ml-model
pip install -r requirements.txt
```

### Prepare Your Data

Organize your dataset into folders:

```text
ml-model/
  data/
    train/
      0/  (no_dr)
      1/  (mild)
      2/  (moderate)
      3/  (severe)
      4/  (proliferative)
    val/
      0/
      1/
      2/
      3/
      4/
```

### Train and Test

Train a model:

```bash
python train.py
```

Test on a single image:

```bash
python predict.py --image path/to/test.jpg
```

The trained model should be saved to:

```text
ml-model/models/dr_model.pth
```

## 2. Set Up the Backend API

From the project root:

```bash
cd backend
pip install -r requirements.txt
```

Create your environment file:

```bash
cp .env.example .env
```

Edit `.env` to point to your trained model and Firebase (if used):

```text
MODEL_PATH=../ml-model/models/dr_model.pth
FIREBASE_CREDENTIALS=path/to/key.json
```

Run the FastAPI server:

```bash
uvicorn app.main:app --reload
```

The API will be available at:

- `http://localhost:8000`
- Interactive docs at `http://localhost:8000/docs`

## 3. Set Up the Frontend

From the project root:

```bash
cd frontend
npm install
```

Create your environment file:

```bash
cp .env.example .env
```

Make sure the API URL matches your backend:

```text
REACT_APP_API_URL=http://localhost:8000
```

Start the React development server:

```bash
npm start
```

Open the app in your browser:

- `http://localhost:3000`

## 4. End-to-End Flow

Once everything is running:

1. Open the frontend in your browser.
2. Log in (once implemented).
3. Upload a fundus (eye) image.
4. View the predicted DR grade (0–4) and confidence.
5. Check history to see previous predictions (once implemented).

## 5. Next Steps for Beginners

- Fill in the ML code in `ml-model/train.py`, `predict.py`, and `utils/`.
- Implement the FastAPI routes in `backend/app/main.py` and integrate the model in `backend/app/model.py`.
- Build the React components in `frontend/src/components/` and wire them to the API via `frontend/src/services/api.js`.

You can take it step by step and commit small changes as you learn.

