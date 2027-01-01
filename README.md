# U-Net Semantic Segmentation on the Oxford-IIIT Pet Dataset

This repository contains a PyTorch implementation of the U-Net architecture for binary semantic segmentation on the Oxford-IIIT Pet dataset. The objective is to segment pet regions from the background using a pixel-wise classification approach.

## Screenshots

![Two line charts: training accuracy rising from about 76% to 92% and training loss falling from 0.50 to 0.20 over 10 epochs.](docs/screenshots/training-curves.webp)

*Training accuracy and loss over 10 epochs.*

![Three rows of cat photos, each with its ground-truth mask and the model's predicted mask. The predictions capture the animal's overall shape but spill into nearby background.](docs/screenshots/predictions.webp)

*Input images, ground-truth masks and the model's predictions. Images from the Oxford-IIIT Pet dataset (Parkhi et al., 2012, CC BY-SA 4.0).*

## Features

* U-Net model with encoder-decoder structure and skip connections
* Binary segmentation using the Oxford-IIIT Pets dataset
* Preprocessing pipeline with resizing and mask binarization
* Training and evaluation on GPU/CPU
* Visualization of model predictions

## Documentation

Refer to the [Jupyter Notebook](U-Net_Semantic_Segmentation.ipynb) for a full walkthrough, and see the [documentation](documentation.pdf) for a detailed description of the methodology, results, and conclusions.

## License

This project is licensed under the MIT License.

## Acknowledgements

* U-Net: Olaf Ronneberger et al., 2015
* Oxford-IIIT Pets Dataset: Omkar M Parkhi et al., 2012
