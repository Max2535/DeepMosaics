# CLAUDE.md - DeepMosaics

## Project Overview
DeepMosaics is an AI-powered tool for automatically adding/removing mosaics from images and videos using deep learning (semantic segmentation + image-to-image translation). Also supports style transfer.

## Tech Stack
- **Language:** Python 3.6+
- **Framework:** PyTorch 1.7.1, torchvision 0.8.2
- **CV:** OpenCV 4.5.1, scikit-image 0.17.2
- **External:** FFmpeg 3.4.6+ (video processing), CUDA/CuDNN (optional GPU)

## Project Structure
```
deepmosaic.py          # Main entry point
cores/                 # Core logic (options.py, add.py, clean.py, style.py, init.py)
models/                # DL models (BiSeNet, Pix2Pix, Pix2PixHD, U-Net, BVDNet)
util/                  # Utilities (ffmpeg.py, image_processing.py, mosaic.py, data.py)
train/                 # Training scripts (train/add/, train/clean/)
make_datasets/         # Dataset creation tools
pretrained_models/     # Pre-trained model storage (.pth files)
tools/                 # Server and model tracing utilities
docs/                  # Documentation
```

## Key Commands
```bash
# Install dependencies
pip install -r requirements.txt

# Add mosaic
python deepmosaic.py --media_path ./imgs/ruoruo.jpg --model_path ./pretrained_models/mosaic/add_face.pth --gpu_id 0

# Remove mosaic
python deepmosaic.py --media_path ./result/ruoruo_add.jpg --model_path ./pretrained_models/mosaic/clean_face_HD.pth --gpu_id 0

# Style transfer
python deepmosaic.py --media_path ./img.jpg --model_path ./pretrained_models/style/style_model.pth --mode style
```

## Key CLI Parameters
- `--media_path` - Input image/video path
- `--model_path` - Pre-trained model file (.pth)
- `--mode` - Operation: auto/add/clean/style (default: auto, auto-detects from model name)
- `--gpu_id` - GPU ID, -1 for CPU (default: 0)
- `--result_dir` - Output directory (default: ./result)
- `--netG` - Generator type: unet_128/unet_256/resnet_9blocks/HD/video (default: auto)

## Architecture
- **BiSeNet** - Semantic segmentation for detecting ROI/mosaic regions
- **Pix2Pix / Pix2PixHD** - Image-to-image translation (mosaic cleaning, style transfer)
- **BVDNet** - Video-specific network for temporal consistency
- **U-Net** - Alternative segmentation model

## Processing Pipeline
1. Load input → extract frames (if video)
2. BiSeNet detects regions of interest
3. Apply mosaic (add mode) or run generator network (clean/style mode)
4. Post-process (edge feathering, color correction)
5. Reconstruct video with audio (if video) → save to result dir

## Development Notes
- CLI arguments defined in `cores/options.py`
- Model loading in `models/loadmodel.py`, inference in `models/runmodel.py`
- FFmpeg wrapper in `util/ffmpeg.py`
- No test suite; verification is done by running inference and checking output
- Pre-trained models must be downloaded separately and placed in `pretrained_models/`
