# YOLOv8 Finetuned Model for EM-Platelet Dataset

## Table of Contents
- [Introduction to YOLOv8](#introduction-to-yolov8)
- [Finetuned Model](#finetuned-model)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [References](#references)

---

## Introduction to YOLOv8

YOLOv8 (You Only Look Once version 8) is the latest state-of-the-art real-time object detection and segmentation model developed by Ultralytics. It builds on the success of previous YOLO versions with significant improvements in accuracy, speed, and ease of use.

![YOLOv8 Introduction](Yolov8_intro.png)

### Key Features:
- **Real-time Detection**: Ultra-fast inference for instant predictions
- **Multiple Task Support**: Object detection, instance segmentation, classification, and pose estimation
- **Transfer Learning**: Pre-trained weights for quick fine-tuning on custom datasets
- **Easy to Use**: Simple Python API for training and inference
- **Cross-Platform**: Works on CPU, GPU, and edge devices

---

## Finetuned Model

This project contains a **custom YOLOv8 instance segmentation model** finetuned on electron microscopy (EM) platelet data. The model detects and segments 4 distinct classes within EM images.

![Finetuned Model Results](Yolov8_Finetuned_EM-platelet%20Dataset.png)

### Model Specifications:
- **Task**: Instance Segmentation
- **Architecture**: YOLOv8 Nano (n)
- **Training Epochs**: 200
- **Classes**: 4
  - **Alpha**: Alpha granules in platelets
  - **Cells**: Cell structures
  - **Mito**: Mitochondria
  - **Vessels**: Vesicles and cellular vessels

### Training Details:
- **Pre-trained Weights**: YOLOv8n-seg.pt (transfer learning)
- **Dataset**: EM Platelet Dataset (converted from binary masks to YOLO format)
- **Results**: Located in `results/200_epochs-1/`
  - Best weights: `weights/best.pt`
  - Final weights: `weights/last.pt`

### Performance:
- See `results.csv` for detailed training metrics
- TensorFlow event logs available for visualization with TensorBoard

---

## Dataset

The dataset is sourced from the **DENSE Cell Segmentation dataset** with permission and attribution:

**Citation:**
```
Guay, M.D., Emam, Z.A.S., Anderson, A.B. et al. 
Dense cellular segmentation for EM using 2D–3D neural network ensembles. Sci Rep 11, 2561 (2021).
```

**Original Dataset:**
- Source: https://leapmanlab.github.io/dense-cell/
- Direct Download: https://www.dropbox.com/s/68yclbraqq1diza/platelet_data_1219.zip

**Data Preparation:**
- Binary masks were converted to YOLO format (.txt annotations)
- Images and labels organized in train/valid splits

---

## Project Structure

```
Yolov8_Finetuned_EM-platelet_Project/
├── README.md                              # Project documentation
├── Intro_to_YOLO_V8.ipynb                # Introduction to YOLOv8 concepts
├── Training_YOLO_V8_EM-platelets.ipynb   # Training notebook
├── Yolov8_intro.png                      # YOLOv8 introduction image
├── Yolov8_Finetuned_EM-platelet Dataset.png  # Model results visualization
├── Yolo_dataset/
│   ├── data.yaml                         # Dataset configuration
│   ├── train/
│   │   ├── images/                       # Training images
│   │   └── labels/                       # Training annotations (40 samples)
│   └── valid/
│       ├── images/                       # Validation images
│       └── labels/                       # Validation annotations (10 samples)
└── results/
    └── 200_epochs-1/
        ├── args.yaml                     # Training arguments
        ├── weights/
        │   ├── best.pt                   # Best model weights
        │   └── last.pt                   # Final model weights
        ├── results.csv                   # Training metrics
        └── events.out.tfevents.*         # TensorBoard logs
```

---

## Installation

### Requirements
- Python 3.8+
- PyTorch with CUDA support (optional but recommended for faster training)

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/Yolov8_Finetuned_EM-platelet.git
cd Yolov8_Finetuned_EM-platelet
```

### Step 2: Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install ultralytics torch torchvision matplotlib pillow numpy pandas
```

---

## Usage

### Running Inference with the Finetuned Model

```python
from ultralytics import YOLO
from PIL import Image

# Load the finetuned model
model = YOLO('results/200_epochs-1/weights/best.pt')

# Run inference on an image
results = model.predict(source='path/to/image.jpg', conf=0.25)

# Display results
for result in results:
    result.show()
    
# Save predictions
results[0].save(filename='predictions.png')
```

### Training a New Model

```python
from ultralytics import YOLO

# Load a pre-trained model
model = YOLO('yolov8n-seg.pt')

# Train the model
results = model.train(data='Yolo_dataset/data.yaml', 
                      epochs=200, 
                      imgsz=640, 
                      device=0)  # device=0 for GPU, device='cpu' for CPU
```

### Using Jupyter Notebooks

1. **Intro_to_YOLO_V8.ipynb**: Learn YOLOv8 fundamentals
2. **Training_YOLO_V8_EM-platelets.ipynb**: Follow the complete training pipeline

---

## Results

Training results are stored in `results/200_epochs-1/`:

- **best.pt**: Best performing model weights during training
- **last.pt**: Model weights from the final epoch
- **results.csv**: Training metrics (precision, recall, mAP, loss, etc.)
- **TensorBoard logs**: `events.out.tfevents.*`

### View Training Progress

```bash
# TensorBoard visualization
tensorboard --logdir=results/200_epochs-1/
```

---

## References

- **YOLOv8 Documentation**: https://docs.ultralytics.com/models/yolov8/
- **YOLOv8 GitHub**: https://github.com/ultralytics/ultralytics
- **YOLO Instance Segmentation Guide**: https://docs.ultralytics.com/tasks/segment/
- **Dataset Paper**: https://www.nature.com/articles/s41598-021-82050-3
- **Ultralytics Hub**: https://hub.ultralytics.com/

---

## License

This project uses the YOLOv8 model (AGPL-3.0 License) and the DENSE Cell Segmentation dataset (refer to original dataset for license).

## Author

Created for electron microscopy analysis of platelets using advanced deep learning techniques.

---

**Last Updated**: 2025
