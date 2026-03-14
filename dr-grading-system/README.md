# Diabetic Retinopathy Grading System

A simple AI app that detects Diabetic Retinopathy from eye images.

## What's Inside
- **ML Model**: Detects DR grade (0-4) from eye images
- **Backend API**: Serves the model and saves results
- **Frontend App**: Web interface to upload and see results

## Quick Start (5 minutes)

1. **Setup ML Model**
```bash
cd ml-model
pip install -r requirements.txt
python train.py  # or use pretrained model
```

2. **Start Backend**
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

3. **Start Frontend**
```bash
cd frontend
npm install
npm start
```

Visit `http://localhost:3000` to use the app!

## Folder Guide
- `ml-model/` - All AI model code
- `backend/` - API server code
- `frontend/` - Web app code
- `docs/` - Setup instructions

## Need Help?
Check the `docs/setup.md` for detailed instructions.

