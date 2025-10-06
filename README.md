# 🐶🐱 Dogs vs Cats Image Classification

This project demonstrates image classification on the popular **Dogs vs. Cats dataset** using Convolutional Neural Networks (CNNs) and **transfer learning** with **VGG16** and **ResNet50**. The goal is to classify images as either a dog or a cat.

---

## 📌 Project Overview

* **Dataset:** Kaggle's [Dogs vs Cats competition dataset](https://www.kaggle.com/competitions/dogs-vs-cats/overview)
* **Task:** Binary image classification
* **Input size:** 224 × 224 × 3 RGB images
* **Techniques:**

  * CNN from scratch
  * Data augmentation for improved generalization
  * Transfer learning with pretrained **VGG16** and **ResNet50**

This project explores both **training a model from scratch** and **leveraging pretrained networks** to improve accuracy and reduce training time.

---

## 🔧 Steps Taken

1. **Dataset Preparation**

   * Downloaded dataset using Kaggle API.
   * Extracted training and test images into separate folders.
   * Resized all images to 224×224 for compatibility with pretrained CNNs.
   * Created labels from filenames (`dog` = 1, `cat` = 0).

2. **Data Exploration**

   * Visualized random images from the dataset.
   * Counted the number of dog and cat images.

3. **Data Augmentation**

   * Applied random transformations including horizontal flip, rotation, and zoom to improve generalization.
   * Visualized augmented images to verify transformations.

4. **Modeling**

   * **CNN from scratch:** 5 convolutional layers with max-pooling, followed by global average pooling and a sigmoid output layer.
   * **CNN with augmentation:** Same architecture, trained with augmented data.
   * **VGG16 Transfer Learning:** Fine-tuned the last 5 layers, added custom dense layers.
   * **ResNet50 Transfer Learning:** Fine-tuned the last 10 layers, added custom dense layers.

5. **Training**

   * Used **binary cross-entropy loss** and **Adam optimizer**.
   * Trained each model for multiple epochs and tracked accuracy and loss.

6. **Evaluation**

   * Evaluated performance on validation and test sets.
   * Calculated **accuracy, precision, recall, F1-score**, and plotted **confusion matrices**.
   * Visualized predictions on test images.

---

## 📊 Results

### Training & Validation Performance

| Metric              | CNN (No Aug) | CNN (With Aug) | VGG16  | ResNet50 |
| ------------------- | ------------ | -------------- | ------ | -------- |
| Training Accuracy   | 99.22%       | 95.36%         | 99.64% | 99.66%   |
| Training Loss       | 0.0223       | 0.1204         | 0.0111 | 0.0108   |
| Validation Accuracy | 92.16%       | 93.88%         | 98.40% | 99.07%   |
| Validation Loss     | 0.3343       | 0.1632         | 0.0925 | 0.0299   |

### Test Set Performance

| Model     | Test Accuracy | Precision | Recall | F1-Score |
| --------- | ------------- | --------- | ------ | -------- |
| VGG16     | 99%           | 0.99      | 0.99   | 0.99     |
| ResNet50  | 99%           | 0.99      | 0.99   | 0.99     |

---

## 🔍 Observations

* **Data augmentation** improves CNN performance and reduces overfitting, even though training accuracy drops slightly.
* **Transfer learning (VGG16 & ResNet50)** drastically improves performance, achieving near-perfect accuracy on the test set.
* **ResNet50** slightly outperforms VGG16 due to deeper architecture and advanced feature extraction.
* **CNNs trained from scratch** are slower to converge and more prone to overfitting.

---

## 🖼 Sample Predictions

Visualizations of model predictions on test images show accurate classification of both dogs and cats, confirming the model’s robustness and generalization.

---

## ⚙️ Requirements

* Python 3.8+
* TensorFlow 2.x
* Keras
* OpenCV
* Matplotlib
* Pandas
* Seaborn

---

## 🔗 References

* [Kaggle Dogs vs Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats/data)
* [VGG16 Paper](https://arxiv.org/abs/1409.1556)
* [ResNet50 Paper](https://arxiv.org/abs/1512.03385)
* [Image Recognization](https://thedatafrog.com/en/articles/dogs-vs-cats/)

---

## ✅ Conclusion

* **CNN from scratch** serves as a good baseline.
* **Data augmentation** improves model generalization and reduces overfitting.
* **Transfer learning using pretrained VGG16 or ResNet50** is highly effective for image classification, achieving near-perfect accuracy on unseen data with **less training time**.
* **ResNet50** is the recommended model for production-level deployment due to its superior accuracy and generalization.

