Brain Tumor MRI Classification

This project classifies brain MRI scans as glioma, meningioma, pituitary tumour or no tumour, using a ResNet50 model pretrained on ImageNet and fine-tuned on MRI data.

Data

The Kaggle Brain Tumor MRI Dataset, with 7,023 images.

How it works
Images are preprocessed with contour cropping and bilateral filtering.
Data augmentation adds variety to the training images.
ResNet50 is fine-tuned with global average pooling, dropout and a softmax layer.
Training uses Adam with learning-rate scheduling.
Results

On 1,311 test images:

Metric	Score
Accuracy	99%
Macro precision	0.99
Macro recall	0.99
Macro F1	0.99
Tech used

Python, TensorFlow

How to run

Install the packages in requirements.txt, download the dataset from Kaggle, then run train.py.

Note

This is a learning project. It is not meant for medical diagnosis.
