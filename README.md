# U-Net Semantic Segmentation on the Oxford-IIIT Pet Dataset

This repository contains a PyTorch implementation of the U-Net architecture for binary semantic segmentation on the Oxford-IIIT Pet dataset. The objective is to segment pet regions from the background using a pixel-wise classification approach.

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
