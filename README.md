# Speaker Identification using MFCC and CNN

## Project Overview
This project implements a Speaker Identification system using Mel Frequency Cepstral Coefficients (MFCCs) and a Convolutional Neural Network (CNN). The system learns speaker-specific characteristics from speech signals and predicts the identity of an unknown speaker based on their voice.

This project is developed as part of the Speech and Image Analysis (SIA) course and demonstrates the practical application of MFCC features in speech processing.

---

## Objective
- Extract MFCC-based features from speech signals
- Train a deep learning model to identify speakers
- Evaluate the system using standard classification metrics

---

## Dataset
- Dataset Used: AudioMNIST
- Description: AudioMNIST contains spoken digit recordings from multiple speakers. Each speaker has multiple audio samples, making it suitable for speaker identification tasks.
- Audio Format: WAV
- Sampling Rate: 16 kHz
- Audio Duration: 1 second per sample

---

## Technologies and Libraries
- Programming Language: Python
- Libraries Used:
  - librosa – audio processing and MFCC extraction
  - numpy, pandas – numerical computations
  - scikit-learn – data splitting and evaluation metrics
  - TensorFlow / Keras – CNN model implementation
  - matplotlib, seaborn – visualization and confusion matrix plotting

---

## Feature Extraction
The following features are extracted from each audio signal:
- MFCC (40 coefficients)
- Delta MFCC (first-order derivative)
- Delta-Delta MFCC (second-order derivative)

All features are combined to form a 2D feature map with fixed dimensions using padding or truncation to ensure uniform input size.

---

## Model Architecture
- Model Type: Convolutional Neural Network (CNN)
- Architecture Components:
  - Convolutional layers for feature learning
  - Max-pooling layers for dimensionality reduction
  - Batch normalization and dropout for regularization
  - Fully connected layers for classification
  - Softmax output layer for multi-class speaker prediction

- Loss Function: Sparse Categorical Cross-Entropy
- Optimizer: Adam

---

## Training and Evaluation
- Data Split:
  - Training: 80%
  - Validation: 10%
  - Testing: 10%

- Evaluation Metrics:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix

The confusion matrix shows strong diagonal dominance, indicating effective speaker classification with minimal misclassification.

---

## Results
- Overall Accuracy: Approximately 95–98% (dataset dependent)
- F1-Score: High and balanced across speakers
- Confusion Matrix: Demonstrates strong speaker discrimination

---

## Prediction
The project includes a prediction function that:
- Accepts a WAV audio file as input
- Extracts MFCC-based features
- Predicts the speaker ID with a confidence score
- Displays top predicted speaker classes

---

## How to Run
1. Install required dependencies:
   pip install librosa numpy pandas scikit-learn tensorflow matplotlib seaborn kagglehub

2. Run the Jupyter Notebook or Python script
3. The AudioMNIST dataset will be downloaded automatically
4. Model training, evaluation, and prediction will run sequentially

---

## Files Included
- sia_project.pdf – Course project report
- speaker_identification.ipynb / .py – Complete implementation code
- best_speaker_model.h5 – Trained CNN model
- label_encoder.pkl – Encoded speaker labels

---

## References
1. T. Ganchev et al., "Comparative evaluation of various MFCC implementations on the speaker verification task," SPECOM, 2005.
2. D. Reynolds, "An overview of automatic speaker recognition technology," ICASSP, 2002.
3. B. Logan, "Mel Frequency Cepstral Coefficients for music modeling," ISMIR, 2000.

---

## Conclusion
This project demonstrates an effective MFCC-based speaker identification system using deep learning. The results confirm that MFCC features combined with CNNs provide strong performance for speaker recognition tasks.
