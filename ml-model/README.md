# ML Model - DR Detection

This folder contains the AI model that detects Diabetic Retinopathy from eye images.

## Folder Structure
- `data/` - Put your training images here
- `models/` - Saved model files
- `utils/` - Helper code for preprocessing
- `train.py` - Train the model
- `predict.py` - Test a single image

## Quick Start

1. **Install**
```bash
pip install -r requirements.txt
```

2. **Prepare Data**
Put images in folders:
```
data/train/
  0/ (no_dr)
  1/ (mild)
  2/ (moderate)
  3/ (severe)
  4/ (proliferative)
data/val/ (same structure)
```

3. **Train Model**
```bash
python train.py
```

4. **Test Model**
```bash
python predict.py --image test.jpg
```

## Files Explained
- `train.py` - Trains the model on your data
- `predict.py` - Makes prediction on one image
- `utils/preprocessing.py` - Resizes and prepares images
- `utils/gradcam.py` - Shows what the model is looking at

## Output
The model will save to `models/dr_model.pth` which the backend will use.

