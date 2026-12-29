# Aircraft Object Localization

**Author:** Thomas O’Sullivan | Phonetix

## Abstract

This research explores bounding box regression as a preprocessing strategy for fine-grained aircraft classification using the FGVC-Aircraft dataset, PyTorch, and Hugging Face.

A modified ResNet-18 architecture predicts aircraft bounding box coordinates, achieving a mean validation Intersection over Union (IoU) of 89.51% after 15 training epochs.

The pipeline incorporates image preprocessing, coordinate scaling, learning rate scheduling, and model checkpointing. Predicted bounding boxes are subsequently mapped to the original image resolution to enable spatially focused cropping.

This work establishes a foundation for investigating the impact of object localization on fine-grained visual classification.

## Dataset & Acknowledgments

Maji, S., Kannala, J., Rahtu, E., Blaschko, M., & Vedaldi, A. (2013). *Fine-Grained Visual Classification of Aircraft.*

Dataset: https://www.robots.ox.ac.uk/~vgg/data/fgvc-aircraft/

The dataset photographs remain the property of their respective copyright holders and are subject to the original dataset's non-commercial research restrictions.
