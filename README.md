# ✍️ Handwritten Digit Classification using ANN

## 📌 Project Overview

This project focuses on building an Artificial Neural Network (ANN) to classify handwritten digits using the **MNIST dataset**.

The model takes an image of a handwritten digit (0–9) as input and predicts which digit it represents. It uses deep learning techniques to learn patterns and features from handwritten digit images.

## 🎯 Objectives

- Understand the working of Artificial Neural Networks (ANN).
- Perform image classification using deep learning.
- Train a neural network on the MNIST dataset.
- Predict handwritten digits with good accuracy.
- Understand data preprocessing, model training, and evaluation.

## 📊 Dataset: MNIST

The MNIST (Modified National Institute of Standards and Technology) dataset is a popular dataset used for handwritten digit recognition.

**Dataset details:**
- Total images: 70,000
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28 pixels
- Color format: Grayscale
- Number of classes: 10 (digits 0–9)

Each image contains a handwritten digit represented by pixel values ranging from 0 to 255.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow / Keras
- MNIST Dataset
- Jupyter Notebook

## ⚙️ Project Workflow

1. **Import Libraries:** Import the required Python libraries.
2. **Load Dataset:** Load the MNIST dataset using TensorFlow/Keras.
3. **Data Preprocessing:**
   - Normalize pixel values from 0–255 to 0–1.
   - Flatten images from 28 × 28 into 784-dimensional vectors.
4. **Build ANN Model:** Create a neural network using dense layers and activation functions.
5. **Compile Model:** Configure the optimizer, loss function, and evaluation metrics.
6. **Train Model:** Train the ANN using the training dataset.
7. **Evaluate Model:** Measure model performance using the testing dataset.
8. **Prediction:** Predict handwritten digits from test images.

## 🧠 Model Architecture

The Artificial Neural Network consists of:

- **Input Layer:** 784 neurons (28 × 28 flattened image).
- **Hidden Layer(s):** Dense layers that learn patterns from the input images.
- **Output Layer:** 10 neurons representing digits from 0 to 9.
- **Activation Function:** ReLU for hidden layers and Softmax for the output layer.

## 📈 Model Evaluation

The model is evaluated using:

- Accuracy
- Loss
- Test dataset predictions

*The final accuracy depends on the model architecture, hyperparameters, and training configuration.*

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/your-username/handwritten-digit-classification.git
```

**2. Navigate to the project directory**

```bash
cd handwritten-digit-classification
```

**3. Install dependencies**

```bash
pip install numpy pandas matplotlib tensorflow jupyter
```

**4. Run Jupyter Notebook**

```bash
jupyter notebook
```

Open the project notebook and run all cells.

## 📂 Project Structure

```text
Handwritten-Digit-Classification/
│
├── handwritten_digit_classification.ipynb
├── README.md
└── requirements.txt
```

## 🔮 Future Improvements

- Experiment with different ANN architectures.
- Improve model accuracy through hyperparameter tuning.
- Implement Convolutional Neural Networks (CNN).
- Build a web application for real-time digit recognition.
- Allow users to upload handwritten digit images for prediction.

## 📚 Key Learnings

- Fundamentals of Artificial Neural Networks.
- Image preprocessing and normalization.
- Working with the MNIST dataset.
- Model training and evaluation.
- Multi-class classification using Softmax.

## 👨‍💻 Author

**KRISHNA GARG**

GitHub: [krishnagarg.dev](https://github.com/krishnagarg.dev)

---

⭐ If you find this project interesting, feel free to star the repository!
