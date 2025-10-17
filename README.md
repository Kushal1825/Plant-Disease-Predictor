## CNN ML END TO END PROJECT
# 🌿 Plant Disease Prediction System

## 💡 Overview
This project is a full-stack proof-of-concept for real-time image classification. It uses a Machine Learning model (trained via Keras/TensorFlow) for predicting plant diseases, exposed through a lightweight FastAPI back-end, and consumed by a simple HTML/JavaScript front-end client.

The FastAPI server hosts the trained model (`1.keras`) and runs on `http://localhost:8000`. The client allows a user to upload a leaf image and sends it to the API for real-time diagnosis.

## 🚀 Project Structure
The file structure is critical for ensuring the relative paths (especially to the model file) work correctly. Please ensure your setup matches this layout:
```
/mlProject-cnn/
├── api/
│ └── main.py # FastAPI code (The server entry point)
├── models/
│ └── 1.keras # Trained Keras ML model (REQUIRED)
└── index.html # Frontend web page (HTML/JS/Tailwind client
```


## 🛠️ Setup and Installation

### 1. Python Environment
This project requires Python 3.8+ and uses several essential machine learning and web packages.

**Navigate to the project root:**

```
cd /mlProject-cnn/
```


**Create and activate a virtual environment (Recommended):**

```
python -m venv venv

For Windows
.\venv\Scripts\activate

For macOS/Linux
source venv/bin/activate
```


**Install Dependencies:**
Install the necessary packages, including fastapi, uvicorn (the ASGI server), and the machine learning stack (tensorflow, numpy, pillow).

```
pip install -r requirements.txt
```


## ▶️ Running the Application
The application requires two steps to be fully functional: starting the back-end API and then launching the front-end client.

### 1. Start the FastAPI Server (Backend)
The server will be hosted on `http://localhost:8000`. We can run it directly using the Python file since it contains the embedded Uvicorn execution block.

**Ensure you are in the project root directory:**

```
cd /mlProject-cnn/
```


**Run the main.py script:**

```
For Windows:
python .\api\main.py

For macOS/Linux:
python api/main.py
```

**Verification:**
You should see terminal output confirming that the server is running on `http://localhost:8000`.

### 2. Launch the Web Client (Frontend)
The client is a single self-contained HTML file that will communicate with the running API.

**Open the HTML file:**
Simply open the `index.html` file in your web browser (Chrome, Firefox, etc.) by double-clicking it or using your browser's "File > Open File..." menu.

**Usage:** 
The page will load, allowing you to upload an image and click "Predict Disease" to send the file to the running FastAPI server for classification.

## Author 

**Kushal K K**

linkedIn : [url](https://www.linkedin.com/in/kushal-kalsariya/)
