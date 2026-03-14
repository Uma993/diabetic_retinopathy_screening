# API Guide

This document describes the planned API for the Diabetic Retinopathy (DR) Grading System backend.

The backend is built with FastAPI and will expose simple REST endpoints for predictions and history.

Base URL (development):

```text
http://localhost:8000
```

## Authentication

For a beginner version, you can start with **no authentication** and later add auth (e.g., Firebase, JWT) if needed.

## Endpoints Overview

- `GET /health` – Check if the server is running.
- `POST /predict` – Upload an eye image and get a DR grade prediction.
- `GET /history` – Retrieve past predictions (for the logged-in user, once auth is added).

---

## `GET /health`

**Description**: Simple health check.

**Request**:

- Method: `GET`
- URL: `/health`

**Response** (example):

```json
{
  "status": "ok"
}
```

---

## `POST /predict`

**Description**: Accepts a single eye image and returns the predicted DR grade.

**Request**:

- Method: `POST`
- URL: `/predict`
- Content-Type: `multipart/form-data`
- Body:
  - `file`: image file (JPEG/PNG) of the fundus (eye).

**Example with `curl`**:

```bash
curl -X POST \"http://localhost:8000/predict\" ^
  -F \"file=@sample_eye.jpg\"
```

*(On Linux/macOS, remove the `^` line continuation and use `\\` instead.)*

**Successful Response** (example):

```json
{
  "grade": 2,
  "label": "moderate",
  "confidence": 0.87,
  "created_at": "2026-03-14T10:00:00Z",
  "id": "prediction_12345"
}
```

Fields:

- `grade` – Integer 0–4.
- `label` – Human-readable description of the grade.
- `confidence` – Float between 0 and 1 (model confidence).
- `created_at` – ISO timestamp when the prediction was made.
- `id` – Unique identifier for the prediction (optional, for history).

The backend will internally:

1. Read and preprocess the image (using code in `ml-model/utils/preprocessing.py`).
2. Run it through the PyTorch model loaded from `models/dr_model.pth`.
3. Return the prediction as JSON.
4. Optionally save the result (e.g., to Firebase) for history.

---

## `GET /history`

**Description**: Returns a list of past predictions.

You can start by returning a static example list, then later connect it to a real database (for example using `app/firebase.py`).

**Request**:

- Method: `GET`
- URL: `/history`

**Response** (example):

```json
{
  "items": [
    {
      "id": "prediction_12345",
      "grade": 2,
      "label": "moderate",
      "confidence": 0.87,
      "image_url": "https://example.com/eye1.jpg",
      "created_at": "2026-03-14T10:00:00Z"
    },
    {
      "id": "prediction_12346",
      "grade": 0,
      "label": "no_dr",
      "confidence": 0.95,
      "image_url": "https://example.com/eye2.jpg",
      "created_at": "2026-03-15T09:30:00Z"
    }
  ]
}
```

Each item represents one prediction event.

---

## How the Frontend Will Use the API

In the React app:

- `src/services/api.js` will contain helper functions like `predict(imageFile)` and `getHistory()`.
- `Upload` page will:
  - Let the user choose an image.
  - Call `POST /predict`.
  - Navigate to the `Results` page with the response.
- `History` page will:
  - Call `GET /history`.
  - Render a list/table of past predictions.

This guide should help you or other beginners understand how the pieces will connect once the endpoints are implemented.

