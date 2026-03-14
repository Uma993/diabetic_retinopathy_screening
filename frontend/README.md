# Frontend Web App

Simple React app to upload images and see predictions.

## Folder Structure
- `src/components/` - All page components
- `src/services/` - API calls to backend
- `src/App.js` - Main app with navigation

## Quick Start

1. **Install**
```bash
npm install
```

2. **Setup Environment**
Copy `.env.example` to `.env`:
```
REACT_APP_API_URL=http://localhost:8000
```

3. **Run App**
```bash
npm start
```

Open `http://localhost:3000`

## Pages
- **Home** - Welcome page
- **Upload** - Choose and upload eye image
- **Results** - See DR grade and confidence
- **History** - View past predictions
- **Login** - Simple login (email/password)

## Make It Your Own
- Change colors in `src/styles/App.css`
- Add your logo to `public/`
- Modify text in components

