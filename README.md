# Handwritten Digit Recognition using Neural Networks

A machine learning project that recognizes handwritten digits from 0 to 9 using the MNIST dataset.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Pillow
- Google Colab

## Dataset

The MNIST dataset contains:
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels
- 10 digit classes (0–9)

An additional set of 30 handwritten-style digit images provided by VirtualWorks was used to test the models on unseen images.

## Preprocessing
- Converted pixel values from 0–255 to 0–1.
- Displayed 10 sample handwritten digits.
- Used a 10% validation split during training.

## Models Implemented

### 1. Dense Neural Network
Architecture:
- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Dense output layer with 10 neurons and Softmax activation

Training duration: 5 epochs.

### 2. Convolutional Neural Network (CNN)
Architecture:
- Two Conv2D layers
- Two MaxPooling2D layers
- Flatten layer
- Dense layer with 64 neurons
- Softmax output layer with 10 classes

Training duration: 5 epochs.

## Model Comparison

| Model | Test Accuracy |
|---|---:|
| Dense Neural Network | 97.67% |
| CNN | 98.98% |

The CNN performed better, achieving an improvement of 1.31 percentage points over the Dense Neural Network.

## Training and Validation Graphs

The following graph compares training and validation accuracy and loss for both models.

![Training and Validation Curves](training_validation_curves.png)

## Incorrect Predictions

The CNN achieved 98.98% accuracy on the MNIST test dataset. It incorrectly classified 102 out of 10,000 test images.

Five incorrect predictions were displayed and examined in the notebook.

![Five Incorrect Predictions](five_incorrect_predictions.png)

## Additional Handwritten Digit Testing

The CNN was tested on 30 additional handwritten-style images supplied by VirtualWorks.

- Correct predictions: 29
- Total images: 30
- Accuracy: 96.67%

One image, `digit_2_3.png`, was incorrectly predicted as 8 instead of 2.

This additional evaluation is separate from the original MNIST test evaluation.

## Conclusion

Both neural network models successfully recognized handwritten digits. The Dense Neural Network achieved 97.67% test accuracy, while the CNN achieved 98.98%. The CNN performed better because convolutional layers learn spatial features such as edges, curves and strokes. The CNN also achieved 96.67% accuracy on the additional 30 handwritten-style images.

## Limitations
- Some handwriting styles may be difficult to recognize.
- The additional test dataset contains only 30 images.
- Performance on synthetic handwritten-style images may differ from real-world handwriting.

## How to Run

1. Download or clone this repository.
2. Open `mnist_starter.ipynb` in Google Colab.
3. Run the notebook cells in order.
4. The MNIST dataset is automatically downloaded through TensorFlow.
5. Upload the additional `my_digits` images if you want to reproduce the extra evaluation.

## Dataset Credits
- MNIST dataset: TensorFlow / Keras.
- Additional handwritten-style images: VirtualWorks internship practice files.
