# Backend API Server

Simple API that loads the ML model and serves predictions.

## Folder Structure
- `app/main.py` - Main server code
- `app/model.py` - Loads and runs the ML model
- `app/firebase.py` - Saves results to database

## Quick Start

1. **Install**
```bash
pip install -r requirements.txt
```

2. **Setup Environment**
Copy `.env.example` to `.env` and add your settings:
```
MODEL_PATH=../ml-model/models/dr_model.pth
FIREBASE_CREDENTIALS=path/to/key.json
```

3. **Run Server**
```bash
uvicorn app.main:app --reload
```

Server runs at `http://localhost:8000`

## API Endpoints

- `POST /predict` - Upload image, get prediction
- `GET /history` - Get past predictions
- `GET /health` - Check if server is running

## Test the API
Open `http://localhost:8000/docs` in your browser for interactive API testing.

