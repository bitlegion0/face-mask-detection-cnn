# 😷 Face Mask Detection using CNN

A deep learning project that classifies whether a person is wearing a face mask or not using a Convolutional Neural Network (CNN).

---

## 📌 Overview

This project builds a binary image classifier to detect:

* 😷 **With Mask**
* ❌ **Without Mask**

The model is trained on real-world image data and achieves strong performance on unseen test data.

---

## 🧠 Model Architecture

The CNN model consists of:

* Conv2D (32 filters) + ReLU
* MaxPooling
* Conv2D (64 filters) + ReLU
* MaxPooling
* Conv2D (128 filters) + ReLU
* MaxPooling
* Flatten
* Dense (128 units) + ReLU
* Dropout (0.5)
* Output Layer (Sigmoid)

---

## ⚙️ Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Scikit-learn
* scikit-image

---

## 📊 Results

* **Training Accuracy:** ~97%
* **Validation Accuracy:** ~96%
* **Test Accuracy:** ~96.7%

---


## 🚀 How to Run the Project

### 1. Clone the repository

```
git clone https://github.com/yourusername/face-mask-detection-cnn.git
cd face-mask-detection-cnn](https://github.com/bitlegion0/face-mask-detection-cnn
```

---

### 2. Install dependencies

```
pip install -r requirements.txt
```

---

### 3. Download Dataset

⚠️ Dataset is not included due to size limitations.

Download from:
https://www.kaggle.com/datasets/omkargurav/face-mask-dataset

---

### 4. Setup Dataset Structure

After downloading, organize like this:

```
dataset/
├── with_mask/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
│
├── without_mask/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
```

---

### 5. Run the Notebook

Open:

```
notebooks/mask_detection.ipynb
```

---

## 📁 Project Structure

```
face-mask-detection-cnn/
│
├── notebooks/
│   └── mask_detection.ipynb
│
├── dataset/              # not included
├── README.md
├── requirements.txt

```

---

## 💡 Key Learnings

* Built and trained a CNN for image classification
* Performed image preprocessing and resizing
* Used Dropout to reduce overfitting
* Evaluated model performance using test data

---

## 🔮 Future Improvements

* 🔥 Transfer Learning (MobileNet / ResNet)
* 🎥 Real-time detection using OpenCV
* 🌐 Deployment using Streamlit or Flask

---

## 📌 Notes

* Images resized to **64x64**
* Binary classification using **sigmoid activation**
* Loss function: **binary_crossentropy**

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---

## 📬 Connect
www.linkedin.com/in/jeswin-sam3012
