# Run All 4 Methods with Image Output and .pkl Files

## 🎨 NEW: Dual RGB + IR Visualization Script

**Empfohlen:** Verwende das neue Script für automatische RGB + IR Visualisierung:

```bash
# Für C2Former (mit Fusion-Checkpoint)
python run_dual_visualization.py --method c2former --use-fusion-checkpoint

# Für RGB Only
python run_dual_visualization.py --method rgb

# Für IR Only  
python run_dual_visualization.py --method ir

# Für Fusion
python run_dual_visualization.py --method fusion

# Für alle Methoden
python run_dual_visualization.py --method all

# Mit angepasstem Score-Threshold
python run_dual_visualization.py --method c2former --score-threshold 0.5
```

### 📁 Ergebnis-Ordner:
```
evaluation_results_c2former/
├── example/
│   ├── rgb/           # RGB Bilder mit Bounding Boxes
│   └── ir/            # IR Bilder mit Bounding Boxes
├── evaluation_results.json
└── evaluation_visualization.png
```

## 🚀 NEW: Simple Dual Output Script

**Für direkte RGB + IR Ausgabe ohne Evaluation:**

```bash
# Für C2Former (mit Fusion-Checkpoint)
python run_simple_dual.py --method c2former --use-fusion-checkpoint

# Für RGB Only
python run_simple_dual.py --method rgb

# Für IR Only  
python run_simple_dual.py --method ir

# Für Fusion
python run_simple_dual.py --method fusion

# Mit angepasstem Score-Threshold
python run_simple_dual.py --method c2former --score-threshold 0.5
```

### 📁 Ergebnis-Ordner:
```
output/
├── images_c2former_rgb/    # RGB Bilder mit Bounding Boxes
├── images_c2former_ir/     # IR Bilder mit Bounding Boxes
├── results_c2former.pkl
└── results_c2former_ir.pkl
```

## 1. C2Former (Dual Modality) - MODIFIED für RGB + IR Output

### Schritt 1: RGB Detection
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former_rgb \
  --show-score-thr 0.3 \
  --eval mAP
```

### Schritt 2: IR Detection
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --out output/results_c2former_ir.pkl \
  --show-dir output/images_c2former_ir \
  --show-score-thr 0.3 \
  --eval mAP
```

### 📁 Ergebnis-Ordner:
```
output/
├── images_c2former_rgb/    # RGB Bilder mit Bounding Boxes
├── images_c2former_ir/     # IR Bilder mit Bounding Boxes
├── results_c2former.pkl
└── results_c2former_ir.pkl
```

## 2. RGB Only (Visible)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_vi.py \
  checkpoints/m3fd_voc_cascade_rcnn_vi_1x/epoch_12.pth \
  --out output/results_rgb.pkl \
  --show-dir output/images_rgbDarken \
  --show-score-thr 0.3 \
  --eval mAP
```

## 3. Infrared Only (TIR)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --out output/results_ir.pkl \
  --show-dir output/images_ir \
  --show-score-thr 0.3 \
  --eval mAP
```

## 4. Fusion
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_fusion.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output/results_fusion.pkl \
  --show-dir output/images_fusion \
  --show-score-thr 0.3 \
  --eval mAP
```

## 🔄 Manuelle RGB + IR Visualisierung

Falls du die manuelle Methode bevorzugst:

### Schritt 1: Object Detection ausführen
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former \
  --show-score-thr 0.3 \
  --eval mAP
```

### Schritt 2: PKL zu COCO konvertieren
```bash
python cocoapi/annotations_eval/pkl_to_coco.py \
    output/results_c2former.pkl \
    c2former_output_coco.json \
    --ground-truth annotations_eval/rgb_gt_test.json \
    --image-width 1000 \
    --image-height 600 \
    --score-threshold 0.3
```

### Schritt 3: Separate RGB + IR Visualisierung
```bash
python cocoapi/annotations_eval/annotation_evaluator.py \
    --rgb-gt annotations_eval/rgb_gt_test.json \
    --ir-gt annotations_eval/ir_gt_test.json \
    --output c2former_output_coco.json \
    --output-folder evaluation_results_C2Former \
    --save-viz \
    --create-separate-viz \
    --rgb-image-dir ../Datasets/M3FD/VOC2012/JPEGImages-backup \
    --ir-image-dir ../Datasets/M3FD/VOC2012/JPEGImages-backup \
    --max-viz-images 10
```

## Folder Structure Created:
```
output/
├── results_c2former.pkl
├── results_rgb.pkl
├── results_ir.pkl
├── results_fusion.pkl
├── images_c2former/
├── images_rgb/
├── images_ir/
└── images_fusion/

evaluation_results_[method]/
├── example/
│   ├── rgb/           # RGB Bilder mit Detektionen
│   └── ir/            # IR Bilder mit Detektionen
├── evaluation_results.json
└── evaluation_visualization.png
```

## 🎯 Was die Bilder zeigen:

- **RGB Ordner:** Sichtbare Bilder mit Bounding Boxes
- **IR Ordner:** Thermal/Infrarot Bilder mit Bounding Boxes
- **Jedes Bild enthält:**
  - Ground Truth Boxes (Grün für RGB, Rot für IR)
  - Model Predictions (Blau)
  - Confidence Scores
  - Legende

Each command will generate:
- `output/results_[method].pkl`: Detection results file
- `output/images_[method]/`: Folder with images showing bounding boxes
- `evaluation_results_[method]/`: Complete evaluation with RGB + IR visualizations
- mAP metrics displayed in terminal



## 🔧 KORRIGIERTER C2Former Command für RGB + IR Output

**Dein ursprünglicher Command (mit Fehler):**
```bash
python tools/test.py configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth --out output/results_c2former.pkl --show-dir output/images_c2former3R --show-score-thr 0.3 --eval mAP
```

**❌ Problem:** Der C2Former-Checkpoint ist beschädigt (0 Bytes)

**✅ Korrigierte Version für RGB + IR Output:**

### Schritt 1: C2Former mit Fusion-Checkpoint (RGB)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former3R_rgb \
  --show-score-thr 0.3 \
  --eval mAP
```

### Schritt 2: IR Detection
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --out output/results_c2former_ir.pkl \
  --show-dir output/images_c2former3R_ir \
  --show-score-thr 0.3 \
  --eval mAP
```

**📁 Ergebnis:**
```
output/
├── images_c2former3R_rgb/    # RGB Bilder mit Bounding Boxes
├── images_c2former3R_ir/     # IR Bilder mit Bounding Boxes
├── results_c2former.pkl
└── results_c2former_ir.pkl
```

## 🆕 NEW: Dual RGB + IR Output Script

**NEW FEATURE:** Use `tools/test_dual.py` to generate both RGB and IR images with detection boxes in a single command!

### Single Command for Both RGB and IR Output:
```bash
python tools/test_dual.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former3R_dual \
  --show-score-thr 0.3 \
  --eval mAP
```

**📁 Output Structure:**
```
output/images_c2former3R_dual/
├── rgb_00001.png     # RGB image with detection boxes
├── ir_00001.png      # IR image with detection boxes  
├── rgb_00002.png     # RGB image with detection boxes
├── ir_00002.png      # IR image with detection boxes
└── ...
```

**✨ Benefits:**
- **Single Command:** Generate both RGB and IR visualizations at once
- **Same Detections:** Both images show identical detection results
- **Consistent Format:** Easy to compare RGB vs IR performance
- **Time Saving:** No need to run separate commands for RGB and IR




# For RGB + IR dual output (NEW!)
python tools/test_dual.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former3T \
  --show-score-thr 0.3 \
  --eval mAP

# Original RGB-only output
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former3R \
  --show-score-thr 0.3 \
  --eval mAP

  python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --out output/results_c2former_ir.pkl \
  --show-dir output/images_c2former3R_ir \
  --show-score-thr 0.3 \
  --eval mAP
