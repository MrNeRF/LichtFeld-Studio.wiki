

# Pose Optimization
Slightly misaligned poses can lead to poor details in reconstructions. To address this, we provide a pose optimization feature that refines camera poses during training. This feature is based on the [3R-GS paper](https://arxiv.org/abs/2504.04294).

## How to Use
LFS provides two modes of pose optimization:

- Direct: This mode optimizes the camera pose offsets directly. Can be enabled with the `--pose-opt direct` flag.
- MLP: This mode optimizes camera embeddings which are passed through a small neural network (which is also trained) that predicts pose offsets. Can be enabled with the `--pose-opt mlp` flag. This method should provide better optimization results, but is slower and uses more memory.


# 3DGUT

3DGUT (3D Gaussian Unscented Transform) is an alternative method of rendering proposed by NVIDIA Research that uses raytracing instead of rasterization. Most significantly, it allows rendering and training with nonlinear projections, like camera models with distortion.

## When to Use
Use 3DGUT when your COLMAP camera model is not PINHOLE or SIMPLE_PINHOLE.

:::warning
RealityScan (formerly RealityCapture) may export datasets with a camera model that has distortion with images that are undistorted. If you attempt to use 3DGUT with a dataset like this, the results will be incorrect. The `--rc` flag can be used to ignore the distortion parameters in this case.
:::

## How to Use
To enable 3DGUT, use the `--gut` flag.

## Supported Camera Models
- SIMPLE_PINHOLE
- PINHOLE
- SIMPLE_RADIAL
- RADIAL
- OPENCV
- FULL_OPENCV
- OPENCV_FISHEYE
- RADIAL_FISHEYE
- SIMPLE_RADIAL_FISHEYE

## References
- [3DGUT: Enabling Distorted Cameras and Secondary Rays in Gaussian Splatting](https://research.nvidia.com/labs/toronto-ai/3DGUT/) - Original paper and project page
- [3dgrut Repository](https://github.com/nv-tlabs/3dgrut) - Reference implementation
- [gsplat 3DGUT pull request](https://github.com/nerfstudio-project/gsplat/pull/667) - Implementation in gsplat which LFS's 3DGUT support is based on

# Timelapse

If you want to see how your reconstruction is progressing during training, you can enable timelapse generation. This will save out images of the current reconstruction at regular intervals. Currently, you can only save renders from a camera pose that corresponds to one of the training images.

## How to Use
To enable timelapse generation, use the `--timelapse-images` flag for every image you save timelapse images for. You can also use the `--timelapse-interval` flag to set how often (in number of training steps) to save out images. The default is every 50 steps.

:::note
The saved images can take up a significant amount of disk space, especially if you are saving images frequently, for many different images, or training on high resolution images (saved image size depends on --resize_factor too). Make sure you have enough disk space available.
:::

### Example
```bash
--timelapse-images IMG_6672.JPG --timelapse-images IMG_6690.JPG --timelapse-interval 100
```

This will save out renders from the camera poses corresponding to `IMG_6672.JPG` and `IMG_6690.JPG` every 100 training steps. The images will be saved in subfolders that correspond to the image names (with the file extension truncated) in the `timelapse` folder inside your output directory (see visual structure below).

```
<output_directory>
├── project.ls
└── timelapse
    ├── IMG_6672
    │   ├── 000100.png
    │   ├── 000200.png
    │   └── ...
    └── IMG_6690
        ├── 000100.png
        ├── 000200.png
        └── ...
```