# CNN Architecture Implementation

This repository contains a comprehensive Jupyter Notebook implementing various Convolutional Neural Network (CNN) architectures using TensorFlow and Keras. It serves as a practical guide and reference for understanding and building classic and modern CNN models.

## 🧠 Architectures Covered

The notebook includes implementations and descriptions of the following architectures:

1.  **LeNet-5**: The classic architecture for handwritten digit recognition (MNIST).
2.  **AlexNet**: A pioneering deep CNN architecture (Description & Structure).
3.  **VGG-16**: A deep architecture with small convolution filters (Implemented on CIFAR-10).
4.  **GoogLeNet (Inception v1)**: Introducing the Inception module for efficient computation (Implemented on CIFAR-10).
5.  **Inception v3**: An improved version of Inception architecture (Transfer Learning on CIFAR-10).
6.  **ResNet-50**: Deep Residual Learning for Image Recognition (Pretrained on ImageNet, adapted for CIFAR-10).
7.  **ResNet-18**: A widely used lightweight ResNet variant (Custom implementation).

## 🛠️ Technologies Used

*   **Python**: Primary programming language.
*   **TensorFlow**: Open-source machine learning framework.
*   **Keras**: High-level neural networks API, running on top of TensorFlow.
*   **NumPy**: Fundamental package for scientific computing with Python.
*   **Matplotlib & Seaborn**: Libraries for data visualization and plotting metrics (Accuracy, Loss, Confusion Matrix).
*   **Scikit-learn**: For evaluation metrics like confusion matrix.

## 📂 Dataset

The models are primarily trained and evaluated on:
*   **MNIST**: Handwritten digits dataset (for LeNet-5).
*   **CIFAR-10**: 60,000 32x32 color images in 10 classes (for VGG, Inception, ResNet variants).

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed. You can install the required dependencies using pip:

```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn
```

### Running the Notebook

1.  Clone the repository:
    ```bash
    git clone https://github.com/Poornachandra-dh/CNN_Architecture.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd CNN_Architecture
    ```
3.  Launch Jupyter Notebook:
    ```bash
    jupyter notebook CNN_architecture.ipynb
    ```
4.  Run the cells sequentially to see the models in action.

## 📊 Results & Visualization

The notebook includes visualizations for:
*   Model Architecture Summaries.
*   Training vs Validation Accuracy plots.
*   Training vs Validation Loss plots.
*   Confusion Matrices for model evaluation.

## 🤝 Contribution

Contributions are welcome! If you find any issues or want to add more architectures (e.g., DenseNet, MobileNet, EfficientNet), feel free to open a pull request.

## 📜 License

This project is licensed under the MIT License.
