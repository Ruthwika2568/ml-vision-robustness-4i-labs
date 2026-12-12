# Vision Model Robustness Analysis – 4i Labs

## Project Overview

This project evaluates the robustness and inference performance of a pretrained ResNet18 deep learning model under different visual disturbances.

The objective is to understand how environmental and image-quality variations affect model prediction confidence and inference latency, particularly for potential real-time edge AI applications.

## Objectives

- Evaluate image classification using ResNet18.
- Analyze model performance under degraded visual conditions.
- Compare prediction confidence across different image transformations.
- Measure inference latency.
- Investigate the limitations of vision models in challenging environments.

## Experimental Conditions

- Original image
- Haze
- Depth shift
- Noise

## Technologies Used

- Python
- PyTorch
- Torchvision
- ResNet18
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook

## Experimental Results

| Condition | Prediction Confidence | Inference Latency |
|---|---:|---:|
| Original | 39.53% | 29.38 ms |
| Haze | 2.15% | 37.12 ms |
| Depth Shift | 26.05% | 36.37 ms |
| Noise | 11.54% | 34.17 ms |

## Key Observations

- Visual disturbances reduced prediction confidence in the tested example.
- Haze produced the largest reduction in confidence.
- Image degradation was associated with increased measured inference latency.
- Further testing across larger datasets and target hardware is required to assess real-world robustness and edge deployment suitability.

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `vision_test.ipynb` and execute the cells sequentially.

## Future Improvements

- Evaluate performance on larger image datasets.
- Compare multiple deep learning architectures.
- Explore model quantization and optimization.
- Evaluate inference performance on edge hardware.
- Improve robustness against environmental disturbances.

## Conclusion

This project demonstrates the importance of evaluating computer vision models under degraded visual conditions before deploying them in real-world applications.
