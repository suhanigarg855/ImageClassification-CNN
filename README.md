# 🧠 Deep CNN Image Classification

This project demonstrates a **Deep Convolutional Neural Network (CNN)** model for classifying facial expressions into **Happy 😄** and **Sad 😔** categories.  
It was developed as part of my deep learning practice to strengthen understanding of CNN architectures and image classification.

---

## 📂 Project Structure
```
IMAGECLASSIFICATION/
│
├── data/
│ ├── happy/
│ └── sad/
│
├── models/
│ └── imageclassifier.h5
│
├── Image_Classification_CNN.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```
---

## ⚙️ Features

- Built and trained a **Deep CNN model** using TensorFlow/Keras  
- Image preprocessing and augmentation using `ImageDataGenerator`  
- Classification between two emotion classes — Happy and Sad  
- Visualization of model performance (accuracy and loss plots)  
- Model saved in `.h5` format for later inference  

---

## 🧩 Technologies Used

- **Python 3**  
- **TensorFlow / Keras**  
- **NumPy**  
- **Matplotlib**  
- **OpenCV** *(optional, if used for preprocessing)*  

---

## 🚀 How to Run

1. **Clone this repository**
   ```bash
   git clone https://github.com/suhanigarg855/ImageClassification-CNN.git
   cd ImageClassification-CNN

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt

3. **Run the Jupyter Notebook**
   ```bash
   jupyter notebook

Then open ```Image_Classification_CNN.ipynb``` and run all cells.

---

## 📊 Results

- Achieved approximately **98% accuracy** on the validation dataset  
- The model successfully distinguishes between **Happy** and **Sad** facial expressions  

### 🖼️ Example Visualization of Predictions
   `Input Image → Predicted Label → Confidence Score`

---

## 📁 Dataset

The dataset consists of two folders:
```
data/
├── happy/ → Images of happy faces
└── sad/ → Images of sad faces
```



> **Note:** The dataset is stored locally and not included in this repository due to size constraints.  
> To run this notebook, create a folder named **`data/`** in your project directory and add two subfolders — **`happy/`** and **`sad/`** — each containing relevant images.


---

## 🧑‍💻 Author

**Suhani Garg**  
Machine Learning Enthusiast | Minor degree in Data Science and Machine Learning (IIT Mandi)  

📧 (suhanigarg855@gmail.com)

🔗 [LinkedIn Profile](https://www.linkedin.com/in/suhani-garg-1441a6228/)

---

## 📜 License

This project is open for learning and personal use.  
You’re welcome to explore, modify, and share it with proper credit to the author.



