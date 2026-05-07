Plant Disease Detection using VGG16
Developed by: Moaz

This project implements a robust deep learning solution to identify and classify plant diseases from leaf images. Using the VGG16 architecture and Transfer Learning, the model is trained to recognize multiple health conditions across various plant species, providing a valuable tool for precision agriculture.

📌 Problem Statement
Plant diseases are a major threat to global food security. Manual identification is slow and requires expert knowledge. This project automates the detection process using Computer Vision, allowing for early intervention and reduced crop loss.

📊 Dataset
The model utilizes the New Plant Diseases Dataset from Kaggle.

Source: New Plant Diseases Dataset (Augmented)
Content: Thousands of images of healthy and diseased plant leaves.
Scale: Covers 38 different class labels (various fruit and vegetable diseases).
🛠️ Technical Implementation
Framework: PyTorch
Architecture: VGG16 (Pre-trained on ImageNet)
Preprocessing & Augmentation:
Resizing to 
224
×
224
224×224 pixels.
Random Horizontal Flips and Rotations (to improve generalisation).
Normalization of pixel values.
Training Details:
Feature layers of VGG16 are frozen to retain pre-trained knowledge.
The final fully connected layer is replaced to match the number of plant disease classes.
Optimizer: Adam (
L
R
=
0.0001
LR=0.0001).
Loss Function: Cross-Entropy Loss.
Data Split: 80% Training, 20% Validation/Testing.
🚀 How to Run
Clone the Repository:
Copy
git clone https://github.com/your-username/plant-disease-detection.git
cd plant-disease-detection
Dataset Setup: The notebook uses kagglehub to download the dataset automatically. Ensure you have the necessary API credentials if running locally.
Run the Notebook: Launch Plant_Disease_Detection_using_VGG16.ipynb in environment like Google Colab or Kaggle.
📈 Key Features
Class Distribution Analysis: Visualization of the dataset balance using Matplotlib and Seaborn.
Performance Metrics: Comprehensive evaluation using Precision, Recall, F1-Score, and a Confusion Matrix.
Inference Pipeline: Includes a predict_image function to test the model on any new leaf image.
📦 Requirements
torch & torchvision
kagglehub
matplotlib
seaborn
scikit-learn
Pillow (PIL)
📜 License
This project is open-source and available under the MIT License.
