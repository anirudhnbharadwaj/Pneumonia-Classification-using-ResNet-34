# Pneumonia classification with ResNet-34

Transfer learning against training from scratch on chest radiographs, compared class by class.

[Project page](https://anirudhnbharadwaj.vercel.app/projects/pneumonia) · [Report](Anirudh%20Narasimha%20Bharadwaj%20-%20A1%20-%20Report.pdf) · [Notebook](pneumonia.ipynb)

![Test predictions of the pretrained model](test_preds_1.2.png)

## Results

Test set of 624 images.

| Initialisation | Accuracy | Normal precision / recall | Pneumonia precision / recall |
|---|---:|---:|---:|
| **ImageNet weights** | **82%** | 0.96 / 0.55 | 0.78 / 0.99 |
| From scratch | 70% | 0.98 / 0.21 | 0.68 / 1.00 |

ImageNet weights add 12 points of accuracy and raise recall on normal cases from 0.21 to 0.55, while
pneumonia recall stays at 0.99.

## Method

- ResNet-34 with dropout of 0.3 before a two class output layer.
- Stratified five fold splits with a weighted sampler for the class imbalance.
- Rotation and flip augmentation at 224 × 224.
- AdamW at 1e-3 with cosine annealing for 10 epochs.

Files ending in `1.1` belong to the model trained from scratch, and `1.2` to the pretrained one.

Course project for CAP 5516 Medical Image Computing, University of Central Florida, 2025.
