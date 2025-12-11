# Classify Waste Products Using Transfer Learning

## Background (Business Context)
EcoClean currently lacks an efficient and scalable method to automate the waste sorting process. The manual sorting of waste is not only labor-intensive but also prone to errors, leading to contamination of recyclable materials. The goal of this project is to leverage machine learning and computer vision to automate the classification of waste products, improving efficiency and reducing contamination rates. The project will use transfer learning with a pre-trained VGG16 model to classify images.

## Goals
The aim of the project is to develop an automated waste classification model that can accurately differentiate between recyclable and organic waste based on images. By the end of this project, you will have trained, fine-tuned, and evaluated a model using transfer learning, which can then be applied to real-world waste management processes.

## Dataset
This project utilizes a fruit image dataset designed for training and testing machine learning models. The data is structured hierarchically, with separate subfolders dedicated to specific fruit categories, containing their respective images.

## Implementation Steps
To utilize this code, follow this workflow:
- Configuration: Define the directory paths for train_path and test_path. Adjust hyperparameters such as image dimensions, batch size, and the number of training epochs to fit your requirements.
- Model Construction:
  - Initialize the VGG16 architecture, excluding the original top classification layer.
  - Append custom classification layers tailored to the specific fruit categories.
  - Compile the model using your preferred loss function and optimizer.
- Data Preparation: specific data generators are created to handle preprocessing and data augmentation.
- Training & Evaluation:
  - Train the model using the training and validation sets.
  - Assess performance by generating confusion matrices for both datasets.
  - Visualize training progress by plotting accuracy and loss metrics over time.
 
## Code Structure
The codebase is organized into the following key components:
- vgg: The pre-trained VGG16 base model (feature extractor) with the classification head removed.
- model: The final architecture, combining the VGG base with custom classification layers.
- train_generator & test_generator: Tools responsible for loading, preprocessing, and augmenting image data during training and inference.
- fit_model: The function that executes the training loop and validates performance against the test set.
- get_confusion_matrix: A method to calculate and retrieve confusion matrices for performance analysis.
- plot_confusion_matrix: A utility function designed to visualize the confusion matrices.
