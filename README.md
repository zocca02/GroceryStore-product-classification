# Grocery Store Product Classification
My project for the exam of Computer Vision and Image Processing of the Master's degree in Computer Engineering at the University of Bologna

The goal was to create a classifier for the 81 classes [Grocery Store Dataset](https://github.com/marcusklasson/GroceryStoreDataset) presented in this [paper](https://arxiv.org/pdf/1901.00711), targeting the fine-grained version of the dataset.

The first task was to create a custom CNN and train it from scratch to achive the highest possible result on the validation split of the dataset (66/67% of validation accuracy obtained). 

The second task was to finetune a resnet18 pretrained on ImageNet1K to improve the previous results (83/84% of validation accuracy obtained).
