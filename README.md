Emotion Detection using Deep Learning (FER-2013)

Overview:
This project focuses on facial emotion recognition using deep learning techniques. The model is trained on the FER-2013 Dataset, which contains grayscale images of faces labeled with different emotions.
The goal is to classify human emotions such as Angry, Happy, Sad, Fear, Surprise, Neutral, and Disgust from facial expressions.

Features:
Deep learning-based emotion classification
Custom Residual CNN (ResNet-inspired) architecture
Data augmentation for improved generalization
Label smoothing to handle noisy labels
Model evaluation using accuracy, confusion matrix, and classification report

Dataset: FER-2013
Image Size: 48 × 48 (grayscale)
Classes:
😠 Angry
🤢 Disgust
😨 Fear
😄 Happy
😢 Sad
😲 Surprise
😐 Neutral
🧠 Model Architecture

The model is built using TensorFlow / Keras and includes:

Convolutional layers
Batch Normalization
Residual (skip) connections
Global Average Pooling
Dense layers with Dropout

Inspired by ResNet architecture to improve performance and avoid vanishing gradients.

Technologies Used:
Python
TensorFlow / Keras
NumPy
Pandas
Matplotlib & Seaborn
Data Preprocessing
Pixel values converted from string to arrays
Normalization (scaling between 0 and 1)
Reshaping into (48, 48, 1)
One-hot encoding of labels
Data Splitting

Dataset is split based on the Usage column:

Training set
Validation set (PublicTest)
Test set (PrivateTest)
Data Augmentation

Used ImageDataGenerator with:
Rotation
Width & height shift
Zoom
Horizontal flip
Shear transformation

This improves model robustness.

Model Training
Optimizer: AdamW
Loss: Categorical Crossentropy (with label smoothing)
Batch Size: 64
Epochs: 80
Callbacks:
Early Stopping
ReduceLROnPlateau
Model Checkpoint

Results
Model evaluated on unseen test data
Metrics:
Accuracy - 69.85
Confusion Matrix
Classification Report

Training vs Validation accuracy and loss graphs are plotted for performance analysis.
Model Saving & Loading
Model is saved in .keras format:
model.save("my_model.keras")

To load:
model = tf.keras.models.load_model("my_model.keras")
