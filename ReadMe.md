# Handwritten Digit Recognition using Deep Learning

A deep learning-based computer vision project that classifies and recognizes handwritten digits (0–9) from input images using a Convolutional Neural Network (CNN).

## Overview
Handwritten digit recognition is a foundational task in optical character recognition (OCR) and computer vision. Due to variations in human handwriting—such as stroke thickness, slant, size, and style—traditional rule-based algorithms struggle to generalize. This project leverages deep learning to automatically extract spatial features from digit images and achieve high classification accuracy.

---

## Deep Learning Process & Workflow

1. **Dataset Acquisition**
   - Uses standard benchmark datasets such as **MNIST** (Modified National Institute of Standards and Technology), consisting of 70,000 grayscale images ($28 \times 28$ pixels) split into 60,000 training images and 10,000 testing images across 10 classes (digits `0` through `9`).

2. **Data Preprocessing**
   - **Reshaping:** Images are reshaped to include a single color channel ($28 \times 28 \times 1$) compatible with 2D convolutional layers.
   - **Normalization:** Pixel intensity values are scaled from `[0, 255]` to `[0, 1]` by dividing by `255.0` to speed up gradient descent convergence.
   - **Label Encoding:** Target labels (`0–9`) are converted into one-hot encoded vectors (or kept as integer indices when using sparse categorical cross-entropy).

3. **Model Architecture (CNN)**
   - **Convolutional Layers (`Conv2D`):** Apply learnable filters (kernels) with **ReLU** activation to detect low-level features (edges, curves) in early layers and high-level digit shapes in deeper layers.
   - **Pooling Layers (`MaxPooling2D`):** Downsample feature maps to reduce spatial dimensions, computational cost, and sensitivity to minor shifts or distortions.
   - **Regularization (`Dropout`):** Randomly deactivates a fraction of neurons during training to prevent overfitting.
   - **Flattening & Dense Layers:** Flattens the 2D feature maps into a 1D vector and passes it through fully connected (`Dense`) layers.
   - **Output Layer:** A 10-unit `Dense` layer with **Softmax** activation that outputs a probability distribution across digits `0` to `9`.

4. **Model Compilation & Training**
   - **Optimizer:** **Adam** (Adaptive Moment Estimation) for dynamic learning rate adjustment.
   - **Loss Function:** **Categorical Cross-Entropy** (or Sparse Categorical Cross-Entropy) to measure the difference between predicted probabilities and true labels.
   - **Training Loop:** The model iterates over mini-batches of training data across multiple epochs, updating weights via backpropagation while tracking validation loss and accuracy.

5. **Evaluation & Inference**
   - **Performance Metrics:** Evaluated on unseen test data using overall classification accuracy, loss curves, and a **Confusion Matrix** to inspect digit-level misclassifications (e.g., `4` vs. `9` or `3` vs. `8`).
   - **Real-World Prediction:** Custom handwritten images undergo grayscale conversion, resizing to $28 \times 28$, color inversion (white digit on black background), and normalization before inference.

---

## Tech Stack
- **Language:** Python 3.x
- **Deep Learning Frameworks:** TensorFlow / Keras (or PyTorch)
- **Data & Image Processing:** NumPy, OpenCV / Pillow
- **Visualization:** Matplotlib, Seaborn

---

## Project Structure
```text
Handwritten-Digit-Recognition/
├── data/                   # Dataset directory
├── models/                 # Saved trained model weights (.h5 / .keras)
├── notebooks/              # Jupyter notebooks for exploration & training
├── src/
│   ├── preprocess.py       # Image normalization & reshaping utilities
│   ├── model.py            # CNN architecture definition
│   ├── train.py            # Training and evaluation pipeline
│   └── predict.py          # Inference script for custom digit images
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
```

---

## Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/handwritten-digit-recognition.git
   cd handwritten-digit-recognition
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Train the model**
   ```bash
   python src/train.py
   ```

4. **Run prediction on a custom image**
   ```bash
   python src/predict.py --image path/to/digit.png
   ```

---

## Team Members

| S. No. | Name | Roll No |
| :--- | :--- | :--- |
| 1 | Kishore S | 727624BAM005 |
| 2 | Mahesh Palani M | 727624BAM006 |
| 3 | Vibuvarsan S | 727624BAM007 |
| 4 | Sam Alex J | 727624BAM008 |
