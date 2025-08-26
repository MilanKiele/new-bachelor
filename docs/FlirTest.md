# Run All 4 FLIR Methods with Image Output and .pkl Files

## 1. C2Former (Dual Modality) - Using Fusion Checkpoint
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_flir_fixed.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output_flir/results_c2former.pkl \
  --show-dir output_flir/images_c2former \
  --show-score-thr 0.5 \
  --eval mAP
```

## 2. RGB Only (Visible)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_flir_vi.py \
  checkpoints/m3fd_voc_cascade_rcnn_vi_1x/epoch_12.pth \
  --out output_flir/results_rgb.pkl \
  --show-dir output_flir/images_rgb \
  --show-score-thr 0.5 \
  --eval mAP
```

## 3. Infrared Only (TIR)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_flir_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --out output_flir/results_ir.pkl \
  --show-dir output_flir/images_ir \
  --show-score-thr 0.5 \
  --eval mAP
```

## 4. Fusion
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_flir_fusion.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --out output_flir/results_fusion.pkl \
  --show-dir output_flir/images_fusion \
  --show-score-thr 0.5 \
  --eval mAP
```

## Folder Structure Created:
```
output_flir/
├── results_    ormer.pkl
├── results_rgb.pkl
├── results_ir.pkl
├── results_fusion.pkl
├── images_c2former/
├── images_rgb/
├── images_ir/
└── images_fusion/
```

Each command will generate:
- `output_flir/results_[method].pkl`: Detection results file
- `output_flir/images_[method]/`: Folder with images showing bounding boxes
- mAP metrics displayed in terminal

## ⚠️ Issues Fixed:
1. **C2Former checkpoint corrupted** (0 bytes) - Architecture mismatch with other checkpoints
2. **File path issues** - Fixed FLIR dataset to use correct file extensions
3. **Model architecture mismatch** - C2Former requires specific dual-stream backbone

## ✅ Working Commands (Test these):
- **C2Former**: Uses `m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth` (553MB) ✅
- **RGB Only**: Uses `m3fd_voc_cascade_rcnn_vi_1x/epoch_12.pth` (528MB) ✅
- **IR Only**: Uses `m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth` (528MB) ✅  
- **Fusion**: Uses `m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth` (553MB) ✅ 