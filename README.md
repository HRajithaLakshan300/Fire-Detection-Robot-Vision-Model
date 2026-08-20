# 🔥 Fire-Detection-Robot-Vision-Model

A real-time fire detection system using YOLOv8 trained on the Roboflow fire dataset. Optimized for deployment on Raspberry Pi using NCNN for embedded/robotic applications with fire localization and angle estimation capabilities.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [Model Information](#model-information)
- [Installation](#installation)
- [Usage](#usage)
- [File Commit Guide](#file-commit-guide)
- [Important Notes](#important-notes)
- [Performance Metrics](#performance-metrics)

## 🎯 Overview

This project implements a state-of-the-art fire detection system using:
- **YOLOv8 Nano** for real-time object detection
- **Roboflow Dataset** with 6 versions of fire detection annotations
- **NCNN Optimization** for Raspberry Pi deployment
- **Live Webcam Processing** for both laptop and embedded systems

## ✨ Features

✅ Real-time fire detection from webcam streams  
✅ Optimized for Raspberry Pi (NCNN model format)  
✅ Fire direction and angle estimation for robotic applications  
✅ Runs on CPU with YOLOv8 Nano (lightweight)  
✅ Pre-trained weights with high accuracy  
✅ Support for both desktop and embedded deployment  
✅ Comprehensive training metrics and visualizations  

## 📁 Project Structure

```
Fire-Detection-Robot-Vision-Model/
├── README.md                           # Project documentation
├── .gitignore                          # Git ignore rules
├── Fire-Detection/                     # Dataset directory
│   ├── data.yaml                       # Dataset configuration (DO NOT MODIFY)
│   ├── train/                          # Training dataset (~70%)
│   │   ├── images/                     # Training images (DO NOT COMMIT)
│   │   └── labels/                     # Training annotations (DO NOT COMMIT)
│   ├── valid/                          # Validation dataset (~20%)
│   │   ├── images/                     # Validation images (DO NOT COMMIT)
│   │   └── labels/                     # Validation annotations (DO NOT COMMIT)
│   └── test/                           # Test dataset (~10%)
│       ├── images/                     # Test images (DO NOT COMMIT)
│       └── labels/                     # Test annotations (DO NOT COMMIT)
│
└── FireDetectionAI/                    # Model training & results
    └── runs/
        ├── detect/                     # Detection inference results (DO NOT COMMIT)
        │   ├── predict/                # Prediction outputs
        │   └── predict-2/              # Additional predictions
        └── fire_yolov8n/               # Final trained model
            ├── args.yaml               # Training arguments (COMMIT)
            ├── results.csv             # Training metrics (COMMIT)
            ├── results.png             # Training visualization (COMMIT)
            ├── weights/
            │   ├── best.pt             # Best PyTorch model (OPTIONAL - LARGE)
            │   ├── last.pt             # Last checkpoint (DO NOT COMMIT - LARGE)
            │   ├── best_ncnn_model/    # NCNN optimized model (COMMIT)
            │   └── best_ncnn_model.zip # Compressed NCNN model (COMMIT)
            ├── *_curve.png             # Performance curves (COMMIT)
            ├── confusion_matrix*.png   # Evaluation metrics (COMMIT)
            └── train_batch*.jpg        # Training visualization (OPTIONAL)
```

## 📊 Dataset

**Source:** Roboflow Universe - Continuous Fire Dataset  
**URL:** https://universe.roboflow.com/-jwzpw/continuous_fire/dataset/6  
**License:** CC BY 4.0  
**Classes:** 1 (fire detection)  
**Format:** YOLO format (bounding box coordinates)  

### Dataset Split
- **Training:** ~70% of samples
- **Validation:** ~20% of samples
- **Testing:** ~10% of samples

⚠️ **IMPORTANT:** The Fire-Detection/train, valid, and test folders contain large image files (NOT included in commits for size optimization). Download/regenerate using:
```bash
# Clone dataset from Roboflow
python download_dataset.py  # If available in your setup
```

Or download directly from: https://universe.roboflow.com/-jwzpw/continuous_fire/dataset/6

## 🤖 Model Information

### Architecture
- **Model:** YOLOv8n (Nano - lightweight)
- **Framework:** PyTorch
- **Optimization:** NCNN for embedded deployment
- **Input Size:** 640×640 pixels
- **Classes:** 1 (fire)

### Model Files
- `best.pt` - PyTorch weights (best validation performance)
- `best_ncnn_model/` - NCNN format for Raspberry Pi
- `best_ncnn_model.zip` - Compressed NCNN model

### Training Details
- **Dataset:** Roboflow v6
- **Epochs:** [Check args.yaml]
- **Batch Size:** [Check args.yaml]
- **Optimizer:** SGD/Adam
- **Augmentation:** Enabled

## 📈 Performance Metrics

Check the training results in `FireDetectionAI/runs/fire_yolov8n/`:
- **results.csv** - Detailed epoch-by-epoch metrics
- **BoxP_curve.png** - Precision curve
- **BoxR_curve.png** - Recall curve
- **BoxF1_curve.png** - F1-score curve
- **confusion_matrix.png** - Prediction confusion matrix
- **results.png** - Complete training visualization

## 🚀 Installation

### Prerequisites
- Python 3.8+
- pip or conda
- Webcam (for inference)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Fire-Detection-Robot-Vision-Model.git
   cd Fire-Detection-Robot-Vision-Model
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   Required packages:
   - `ultralytics` - YOLOv8 implementation
   - `opencv-python` - Image processing
   - `torch` and `torchvision` - Deep learning framework

4. **Download dataset** (if not included)
   ```bash
   # Download from Roboflow: https://universe.roboflow.com/-jwzpw/continuous_fire/dataset/6
   # Extract to Fire-Detection/ folder
   ```

## 💻 Usage

### Real-time Fire Detection (Webcam)

**Laptop/Desktop:**
```bash
python detect_fire_webcam.py --weights FireDetectionAI/runs/fire_yolov8n/weights/best.pt --conf 0.5
```

**Raspberry Pi (NCNN):**
```bash
# Requires ncnn library installed
python detect_fire_ncnn.py --weights FireDetectionAI/runs/fire_yolov8n/weights/best_ncnn_model/ --conf 0.5
```

### Inference on Images/Videos
```bash
python inference.py --input path/to/image.jpg --weights best.pt --conf 0.5
```

### Training/Fine-tuning
```bash
yolo detect train data=Fire-Detection/data.yaml model=yolov8n.pt epochs=100 imgsz=640
```

## 📤 File Commit Guide

### ✅ FILES TO COMMIT TO GITHUB

```
✓ README.md
✓ .gitignore
✓ FireDetectionAI/runs/fire_yolov8n/args.yaml
✓ FireDetectionAI/runs/fire_yolov8n/results.csv
✓ FireDetectionAI/runs/fire_yolov8n/results.png
✓ FireDetectionAI/runs/fire_yolov8n/*_curve.png
✓ FireDetectionAI/runs/fire_yolov8n/confusion_matrix.png
✓ FireDetectionAI/runs/fire_yolov8n/confusion_matrix_normalized.png
✓ FireDetectionAI/runs/fire_yolov8n/labels.jpg
✓ FireDetectionAI/runs/fire_yolov8n/weights/best_ncnn_model/ (NCNN model)
✓ FireDetectionAI/runs/fire_yolov8n/weights/best_ncnn_model.zip
✓ Fire-Detection/data.yaml (dataset config)
✓ requirements.txt (if present)
✓ Python scripts (*.py - training/inference code)
```

### ❌ FILES TO IGNORE (in .gitignore)

```
# Large Dataset Files (DO NOT COMMIT - Very Large!)
Fire-Detection/train/images/
Fire-Detection/train/labels/
Fire-Detection/valid/images/
Fire-Detection/valid/labels/
Fire-Detection/test/images/
Fire-Detection/test/labels/

# Large Model Files
FireDetectionAI/runs/fire_yolov8n/weights/best.pt (100+ MB)
FireDetectionAI/runs/fire_yolov8n/weights/last.pt
FireDetectionAI/runs/detect/ (inference outputs)

# Python & IDE
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
.venv
.vscode/
.idea/
*.egg-info/
dist/
build/

# System
.DS_Store
.env
*.log

# Temporary
*.tmp
*.temp
.cache/
```

## ⚠️ Important Notes

### DO NOT CHANGE THESE FILES/DIRECTORIES

🔴 **DATASET - Do NOT modify:**
```
Fire-Detection/data.yaml          # Dataset configuration
Fire-Detection/train/labels/*     # Training annotations
Fire-Detection/valid/labels/*     # Validation annotations
Fire-Detection/test/labels/*      # Test annotations
```

These files are part of the Roboflow dataset and changes will affect model training reproducibility. If you need to modify:
1. Create a new dataset version
2. Update `data.yaml` with new version info
3. Document changes in README

🔴 **TRAINED WEIGHTS - Do NOT delete:**
```
FireDetectionAI/runs/fire_yolov8n/weights/best_ncnn_model/
```

This is the production model. If you need to retrain:
1. Keep the original weights as backup
2. Create a new folder: `fire_yolov8n_v2/`
3. Document the changes and improvements

### Git Commands

**Initialize repository (first time):**
```bash
git init
git add .
git commit -m "Initial commit: Fire detection model with YOLO and NCNN optimization"
git branch -M main
git remote add origin https://github.com/yourusername/Fire-Detection-Robot-Vision-Model.git
git push -u origin main
```

**Subsequent commits:**
```bash
git add .
git commit -m "Description of changes"
git push origin main
```

**Check what will be committed:**
```bash
git status
git diff --cached
```

## 🔄 Troubleshooting

### Dataset size too large?
- Don't commit image files, only keep `data.yaml`
- Document the download link in README
- Users can download from Roboflow directly

### Model file (*.pt) too large for GitHub?
- GitHub LFS can store large files (~2GB limit per file without LFS)
- For large models, use GitHub Releases or Cloud Storage (Hugging Face, S3)
- NCNN model format is smaller and recommended for distribution

### Cannot find best.pt or last.pt?
- These files may be in `.gitignore` (expected)
- Re-train or download model weights separately
- Check releases or cloud storage for pre-trained weights

## 📝 License

CC BY 4.0 (Same as Roboflow Dataset)

## 👤 Author

Your Name / Organization

## 📞 Contact & Support

For issues, questions, or contributions:
- Open an issue on GitHub
- Email: your.email@example.com
