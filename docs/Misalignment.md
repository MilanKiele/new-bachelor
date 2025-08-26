# Installation

Added cocoapi for mAP50 calculation

# Run Misalignment on Image Dataset


python /workspace/misalignment/misalignment_simulator.py /workspace/misalignment/JPEGImages --darken 0.9 --transform-annotations
python /workspace/misalignment/misalignment_simulator.py /workspace/misalignment/JPEGImages --translation-x 3 --translation-y 3 --transform-annotations
python /workspace/misalignment/misalignment_simulator.py /workspace/misalignment/JPEGImages --rotation 10 --scale 1.1 --translation-x 10 --translation-y 15 --transform-annotations
python /workspace/misalignment/misalignment_simulator.py /workspace/misalignment/JPEGImages --scale 1.1
python /workspace/misalignment/misalignment_simulator.py /workspace/misalignment/JPEGImages --translation-x 3 --translation-y 2 --transform-annotations



# COCO MAP with RGB + IR + Output Comparison

## 🔧 FIXED: Corrected Evaluation Commands

## convert pkl to mcoco format:
rm -r annotations_eval/evaluations_results/

### Step 1: Fix Ground Truth Image Names
```bash
# Fix image naming issues (ground truth expects "17.png" but files are "00017.png")
python cocoapi/annotations_eval/fix_image_paths.py \
    --gt-file annotations_eval/rgb_gt_test.json \
    --image-dir Datasets/M3FD/VOC2012/JPEGImages-backup \
    --output-file annotations_eval/rgb_gt_test_fixed.json

python cocoapi/annotations_eval/fix_image_paths.py \
    --gt-file annotations_eval/ir_gt_test.json \
    --image-dir Datasets/M3FD/VOC2012/JPEGImages-backup \
    --output-file annotations_eval/ir_gt_test_fixed.json
```

### Step 2: Convert PKL to COCO with Correct Image Info
```bash
python cocoapi/annotations_eval/pkl_to_coco.py \
    output/results_c2former.pkl \
    c2former_output_coco_fixed.json \
    --ground-truth annotations_eval/rgb_gt_test_fixed.json \
    --image-width 1000 \
    --image-height 600 \
    --score-threshold 0.3
```

### Step 3: Run Evaluation with Corrected Paths
```bash
python cocoapi/annotations_eval/annotation_evaluator.py \
    --rgb-gt annotations_eval/rgb_gt_test_fixed.json \
    --ir-gt annotations_eval/ir_gt_test_fixed.json \
    --output annotations_eval/c2former_output_coco_fixed.json \
    --output-folder evaluation_results_C2Former_fixed \
    --save-viz \
    --create-separate-viz \
    --rgb-image-dir Datasets/M3FD/VOC2012/JPEGImages-backup \
    --ir-image-dir Datasets/M3FD/VOC2012/JPEGImages-backup \
    --max-viz-images 10
```

### 🚀 One-Command Fix (Recommended)
```bash
# Run the comprehensive fix script
python fix_evaluation.py --run-all
```

## 📋 Convert VOC to Ground Truth COCO (Original Process)

If you need to recreate the ground truth files from scratch:

```bash
# Copy RGB ground truth as base
cp rgb_gt_test.json ir_gt_test.json

# Convert RGB ground truth from VOC format
python cocoapi/annotations_eval/voc_to_coco.py \
    ../Datasets/M3FD/VOC2012/Annotations \
    rgb_gt_test.json \
    --image-set ../Datasets/M3FD/VOC2012/ImageSets/Main/test.txt

# Convert IR ground truth from VOC format (if available)
python cocoapi/annotations_eval/voc_to_coco.py \
    ../Datasets/M3FD/VOC2012/Annotations \
    infrared_gt_test.json \
    --image-set ../Datasets/M3FD/VOC2012/ImageSets/Main/test.txt
```

## Issues Fixed:

1. **❌ Wrong Image Paths**: Fixed `/data/M3FD/VOC2012/JPEGImages` → `Datasets/M3FD/VOC2012/JPEGImages-backup`
2. **❌ Wrong Image Naming**: Fixed `17.png` → `00017.png` (added leading zeros)
3. **❌ Wrong Image Dimensions**: Fixed `1024x768` → `1000x600` (actual M3FD dimensions)
4. **❌ Coordinate Scaling**: Fixed bounding box scaling from model resolution to actual image resolution
5. **❌ mAP50 Calculation**: Now uses correct image metadata and coordinate systems

## Expected Results After Fix:

- ✅ Images will be found and loaded correctly
- ✅ Bounding boxes will be drawn in correct positions
- ✅ mAP50 will be calculated with proper IoU matching
- ✅ Visualizations will show accurate detections vs ground truth

## 📊 Previous Results (Incorrect):
📷 RGB Spectrum Results:
  Precision: 0.0055
  Recall:    0.0042
  F1-Score:  0.0047
  AP50:      0.5969
  TP: 20, FP: 3622, FN: 4773

🔥 Infrarot Spectrum Results:
  Precision: 0.0055
  Recall:    0.0042
  F1-Score:  0.0047
  AP50:      0.5969
  TP: 20, FP: 3622, FN: 4773

🔄 Combined Results:
  Precision: 0.0055
  Recall:    0.0042
  F1-Score:  0.0047
  AP50:      0.5969
  Total TP: 40, FP: 7244, FN: 9546

## 📊 Expected Results After Fix:
- Higher precision and recall values
- More accurate mAP50 scores
- Correct bounding box visualizations
- Proper true positive/false positive counts