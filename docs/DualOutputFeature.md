# Dual RGB + IR Output Feature

## Overview

This feature extends the MMDetection test script to generate both RGB and IR images with detection boxes in a single command. This is particularly useful for multi-modal datasets like M3FD and FLIR that contain both RGB and infrared image pairs.

## What's New

### New Script: `tools/test_dual.py`

A modified version of the original `tools/test.py` that:
- Loads both RGB (`img`) and IR (`img_tir`) images from the dataset
- Applies the same detection results to both image types
- Saves both RGB and IR visualizations with detection boxes
- Uses consistent naming convention with `rgb_` and `ir_` prefixes

## Usage

### Basic Command

```bash
python tools/test_dual.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth \
  --out output/results_c2former.pkl \
  --show-dir output/images_c2former3R_dual \
  --show-score-thr 0.3 \
  --eval mAP
```

### Output Structure

```
output/images_c2former3R_dual/
├── rgb_00001.png     # RGB image with detection boxes
├── ir_00001.png      # IR image with detection boxes  
├── rgb_00002.png     # RGB image with detection boxes
├── ir_00002.png      # IR image with detection boxes
└── ...
```

## Key Features

### 1. Dual Image Processing
- Automatically detects if IR images (`img_tir`) are available in the dataset
- Processes both RGB and IR images through the same detection pipeline
- Maintains image quality and resolution for both modalities

### 2. Consistent Detection Results
- Uses identical detection results for both RGB and IR visualizations
- Ensures fair comparison between modalities
- Same confidence thresholds and bounding box coordinates

### 3. Compatible with Existing Pipelines
- Works with any dataset that uses `LoadPairedImageFromFile`
- Compatible with M3FD, FLIR, and other multi-modal datasets
- Uses same command-line interface as original test script

### 4. Flexible Output Options
- Same `--show-dir` parameter for output directory
- Same `--show-score-thr` for confidence threshold
- Same evaluation metrics and output formats

## Technical Implementation

### Modified Functions

#### `single_gpu_test_dual()`
- Enhanced version of `single_gpu_test()` from `mmdet/apis/test.py`
- Handles both `img` and `img_tir` tensors
- Generates separate visualizations for each modality

#### Key Changes:
```python
# Load both RGB and IR tensors
img_tensor = data['img'][0]
img_tir_tensor = data['img_tir'][0] if 'img_tir' in data else None

# Convert both to images
imgs = tensor2imgs(img_tensor, **img_metas[0]['img_norm_cfg'])
if img_tir_tensor is not None:
    imgs_tir = tensor2imgs(img_tir_tensor, **img_metas[0]['img_norm_cfg'])

# Save both with detection boxes
out_file_rgb = osp.join(out_dir, 'rgb_' + img_meta['ori_filename'])
out_file_ir = osp.join(out_dir, 'ir_' + img_meta['ori_filename'])
```

## Supported Datasets

### M3FD Dataset
- Uses `LoadPairedImageFromFile` pipeline
- RGB images: `{id}.png`
- IR images: `{id}_tir.png`
- Both images share same annotations

### FLIR Dataset  
- Uses `LoadPairedImageFromFile` pipeline
- RGB images: `{id}_RGB.jpg`
- IR images: `{id}_PreviewData.jpeg`
- Class mapping from FLIR to M3FD format

## Comparison with Original Script

| Feature | Original `test.py` | New `test_dual.py` |
|---------|-------------------|-------------------|
| RGB Output | ✅ | ✅ |
| IR Output | ❌ | ✅ |
| Single Command | ❌ | ✅ |
| Same Detections | N/A | ✅ |
| File Prefixing | ❌ | ✅ (`rgb_`, `ir_`) |
| Dataset Compatibility | All | Multi-modal only |

## Benefits

### 1. Time Efficiency
- Single command generates both RGB and IR outputs
- No need to run separate commands for each modality
- Faster workflow for multi-modal analysis

### 2. Consistency
- Identical detection results applied to both modalities
- Fair comparison between RGB and IR performance
- Same confidence thresholds and parameters

### 3. Analysis Convenience
- Easy side-by-side comparison of RGB vs IR
- Consistent file naming for automated processing
- Simplified evaluation pipeline

### 4. Research Applications
- Multi-modal object detection evaluation
- Cross-modal performance analysis
- Dataset quality assessment

## Example Use Cases

### 1. Model Performance Comparison
```bash
# Generate both RGB and IR outputs
python tools/test_dual.py configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/model.pth --show-dir output/comparison --eval mAP

# Compare detection quality between modalities
# Check output/comparison/rgb_*.png vs output/comparison/ir_*.png
```

### 2. Dataset Analysis
```bash
# Analyze detection performance on both modalities
python tools/test_dual.py configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/model.pth --show-dir output/analysis --show-score-thr 0.5
```

### 3. Visualization Generation
```bash
# Create visualizations for paper/presentation
python tools/test_dual.py configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/model.pth --show-dir output/paper_figures --show-score-thr 0.7
```

## Troubleshooting

### Common Issues

1. **No IR Images Generated**
   - Check if dataset uses `LoadPairedImageFromFile`
   - Verify `img_tir` field exists in data loader
   - Ensure IR image files exist in dataset

2. **File Not Found Errors**
   - Verify dataset paths are correct
   - Check image file naming conventions
   - Ensure dataset configuration is correct

3. **Memory Issues**
   - Reduce batch size if needed
   - Use smaller image scales
   - Process fewer images at once

### Debugging

Enable verbose output to debug issues:
```bash
python tools/test_dual.py configs/... checkpoint.pth \
  --show-dir output/debug --show-score-thr 0.3 2>&1 | tee debug.log
```

## Future Enhancements

### Potential Improvements
1. **Separate Confidence Thresholds**: Different thresholds for RGB vs IR
2. **Modality-Specific Post-processing**: Different visualization styles
3. **Batch Processing**: Process multiple image pairs simultaneously
4. **Video Support**: Extend to video sequences with paired frames

### Integration Ideas
1. **Evaluation Scripts**: Automated RGB vs IR performance comparison
2. **Visualization Tools**: Side-by-side comparison viewers
3. **Metrics**: Cross-modal consistency metrics
4. **Export Formats**: Support for different output formats

## Conclusion

The dual RGB + IR output feature provides a powerful tool for multi-modal object detection analysis. It simplifies the workflow for researchers working with paired RGB-IR datasets while maintaining consistency and quality in the generated visualizations.

For questions or issues, please refer to the main documentation or create an issue in the project repository. 