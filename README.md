# 🌱 Streamlit End-to-End Plant Disease CNN Image Classifier

## 📌 Project Description
This project is an **End-to-End Plant Disease Classification** system that uses **Deep Learning** to identify and classify plant diseases from images. The model is based on a **Convolutional Neural Network (CNN)** and is deployed using **Streamlit**, allowing users to upload plant leaf images and receive real-time disease predictions. This tool is particularly useful for **farmers, agricultural experts, and researchers** to detect plant diseases early and take preventive actions.

## 🚀 Features
- **Deep Learning-Based Image Classification** – Utilizes a **trained CNN model** to classify plant diseases.
- **Streamlit Web App** – Provides an easy-to-use interface for uploading images and obtaining instant predictions.
- **Image Preprocessing & Augmentation** – Enhances model performance with **data augmentation techniques**.
- **Explainable AI (Optional)** – Uses **Grad-CAM** to visualize model decisions.
- **Deployment Ready** – Can be deployed on **Streamlit Cloud** or **local servers**.

## 🛠 Tech Stack
- **Python** – Core programming language.
- **TensorFlow/Keras** – Model training and evaluation.
- **OpenCV & PIL** – Image preprocessing.
- **Streamlit** – Interactive web application.
- **NumPy & Pandas** – Data handling.
- **Matplotlib & Seaborn** – Visualization of results.

## 📂 Project Structure
```
Streamlit-End-to-End-Plant_Disease_CNN_Image_Classifier/
│── models/               # Trained CNN models
│── data/                 # Dataset for training & testing
│── app.py                # Main Streamlit app script
│── requirements.txt      # Required dependencies
│── README.md             # Project documentation
│── utils.py              # Helper functions for preprocessing
```



## 🔧 Installation & Setup
### 1️⃣ Clone the Repository
```bash
git clone https://github.com/mahmoud-abdelhamid-ai/Streamlit-End-to-End-Plant_Disease_CNN_Image_Classifier.git
cd Streamlit-End-to-End-Plant_Disease_CNN_Image_Classifier
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the Streamlit App
```bash
streamlit run app.py
```

## 📊 Model Training (Optional)
To retrain the CNN model with a custom dataset, update the `data/` directory and run:
```bash
python train.py
```

## 🔗 Deployment
You can deploy the Streamlit app on platforms like **Streamlit Cloud, Hugging Face Spaces, or Heroku**.

## 📝 License
This project is licensed under the **MIT License**.

## 🤝 Contribution
Feel free to contribute! Open an **issue** or submit a **pull request**.

## 📬 Contact
For any queries, reach out via **[LinkedIn](https://www.linkedin.com/in/mahmoud-abdulhamid-052244230/)** or **[GitHub](https://github.com/mahmoud-abdelhamid-ai/)**.

