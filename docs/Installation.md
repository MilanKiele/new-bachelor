# Installation

## 1. Install minimum version requirements but suitable for graphics card:
- example Dockerfile optimized for 3070ti.

## 2. Build docker
```bash
docker build -t mmdetection-c2former -f docker/Dockerfile .
```

## 3. Starten des Dockers

### test if gpu supports docker:
```bash
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi
```

### gpu support
```bash
docker run -it \    
  --name mmdetection-c2former \
  --device=nvidia.com/gpu=all \
  -v /home/megamind/Projects/new-bachelor/Datasets/M3FD:/data/M3FD \
  -v /home/megamind/Projects/new-bachelor/MMDetection-C2Former:/workspace \
  mmdetection-c2former:latest
```

```bash
docker run -it --gpus all \
  --name mmdetection-c2former \
  --device=nvidia.com/gpu=all \
  -v /home/megamind/Projects/new-bachelor/Datasets:/data \
  -v /home/megamind/Projects/new-bachelor/MMDetection-C2Former:/workspace \
  mmdetection-c2former:latest
```

### only cpu
```bash
docker rm -f mmdetection-c2former
```
```bash
docker run -it \
  --name mmdetection-c2former \
  -v /home/megamind/Projects/new-bachelor/Datasets/M3FD:/data/M3FD \
  -v /home/megamind/Projects/new-bachelor/MMDetection-C2Former:/workspace \
  mmdetection-c2former:latest
```

# 4. Download checkpoints
12 Epoch:
Google Drive: https://drive.google.com/file/d/1B9kxgc68Unnr0yM7fl-cx7X-jQCHtFPk/view?usp=sharing

# 5. Update configs for data paths
cascade_rcnn_c2former_fpn_1x_m3fd 
1x_m3fd, fusion, vis, ir


# 6. Install Requirements:
```bash
cd /workspace/
pip install -e .
pip install -r requirements.txt
pip install e2cnn
pip uninstall mmcv-full
pip install mmcv-full==1.7.1 -f https://download.openmmlab.com/mmcv/dist/cu111/torch1.8/index.html
```needs to be checked frequrently


# 7. Run Base:
### 1. C2Former (Dual Modality)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_c2former_fpn_1x_m3fd.py \
  checkpoints/m3fd_voc_cascade_rcnn_c2former_1x/epoch_12.pth \
  --eval mAP
```

### 2. RGB Only (Visible)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_vi.py \
  checkpoints/m3fd_voc_cascade_rcnn_vi_1x/epoch_12.pth \
  --eval mAP
```

### 3. Infrared Only (TIR)
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_ir.py \
  checkpoints/m3fd_voc_cascade_rcnn_ir_1x/epoch_12.pth \
  --eval mAP
```

### 4. Fusion
```bash
python tools/test.py \
  configs/cascade_rcnn/cascade_rcnn_r50_fpn_1x_m3fd_fusion.py \
  checkpoints/m3fd_voc_cascade_rcnn_fusion_1x/epoch_12.pth \
  --eval mAP
```
