# AGRIMITRA – AI-Powered Farmer Assistance System

An intelligent agricultural decision-support platform that helps farmers detect crop diseases, predict mandi prices, and receive personalized farming recommendations through a multilingual voice-enabled interface.

---

## Demo Video

🎥 **Project Demo:** https://youtu.be/V0ntv5GaOYw?si=qh-mNu17--5EXslU

---

## Project Overview

AgriMitra is an AI-powered farmer assistance system developed to address critical agricultural challenges such as crop disease identification, market price fluctuations, and limited access to expert guidance. The platform combines Deep Learning, Machine Learning, and Voice-Based Interaction to provide farmers with real-time insights and actionable recommendations.

The system enables farmers to upload tomato leaf images for disease detection, access mandi price predictions, receive personalized farming advice, and interact with the platform using voice commands in regional languages.

---

## Key Features

### Crop Disease Detection

* Detects tomato leaf diseases using a MobileNetV2-based CNN model.
* Supports early disease identification and preventive action.
* Provides accurate classification of healthy and infected leaves.
* Achieves high prediction accuracy using transfer learning techniques.

### Mandi Price Prediction

* Predicts crop prices using Machine Learning models trained on historical market data.
* Provides real-time market insights and trend analysis.
* Helps farmers make informed selling decisions.

### Voice-Based Farmer Assistance

* Supports multilingual voice interaction using Web Speech API.
* Converts speech into text for seamless communication.
* Improves accessibility for farmers with limited digital literacy.

### Personalized Farming Recommendations

* Generates crop-specific recommendations based on detected diseases and market trends.
* Provides guidance on pesticides, fertilizers, irrigation, and crop management.
* Offers actionable insights for improving productivity.

### User-Friendly Dashboard

* Simple and responsive web interface.
* Easy navigation for all system modules.
* Real-time display of predictions and recommendations.

---

## System Architecture

The platform integrates multiple AI-powered modules:

* Voice Interaction Module
* Crop Disease Detection Module
* Mandi Price Prediction Module
* Recommendation Engine
* AI Chat Assistant
* Database Management Module

These modules work together to provide a unified agricultural assistance platform.

---

## Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Python
* Flask

### Machine Learning & Deep Learning

* TensorFlow
* Keras
* Scikit-learn
* MobileNetV2
* CNN (Convolutional Neural Network)

### APIs

* Groq API
* Web Speech API

### Libraries

* NumPy
* Pandas
* Matplotlib

---

## Dataset

The crop disease detection model is trained using the PlantVillage Tomato Leaf Dataset containing healthy and diseased tomato leaf images across multiple disease categories.

### Disease Classes

* Healthy
* Early Blight
* Late Blight
* Leaf Mold
* Septoria Leaf Spot
* Bacterial Spot
* Target Spot
* Mosaic Virus
* Yellow Leaf Curl Virus

---

## Features Demonstrated

* Tomato Leaf Disease Classification
* Real-Time Disease Diagnosis
* Market Price Prediction
* Voice-Based Query Processing
* Personalized Agricultural Recommendations
* Multilingual Support

---

## Installation & Setup

### Prerequisites

* Python
* Node.js
* Groq API Key

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

### Run the Application

Open **3 separate terminals**.

#### Terminal 1 – AI Chat Backend

```bash
cd AgriMitra
cd backend
python ai_chat.py
```

#### Terminal 2 – Main Backend

```bash
cd AgriMitra
cd backend
python app.py
```

#### Terminal 3 – Frontend

```bash
cd AgriMitra
npm start
```

---

## Screenshots

### Home Page

![Home Page](AgriMitra/screenshots/home.jpeg)

### Disease Detection

![Disease Detection](AgriMitra/screenshots/disease.jpeg)

### Mandi Price Prediction

![Mandi Price Prediction](AgriMitra/screenshots/mandi.png)

### Personalized Recommendations

![Recommendations](AgriMitra/screenshots/recommendation.jpeg)

### AI Chat Assistant

![AI Chat Assistant](AgriMitra/screenshots/bot.jpeg)
---

## Future Enhancements

* Mobile Application Development
* IoT-Based Field Monitoring
* Weather Forecast Integration
* Government Scheme Recommendations
* Support for Multiple Crops
* Enhanced Market Prediction Models
* Cloud Deployment and Scalability
* Additional Regional Language Support

---

## Contributors

* K. Lakshmi Yasasvi
* Adifa Saniya
* Hansini Gundu

---

## License

This project was developed as part of an Industrial Oriented Mini Project at BVRIT Hyderabad College of Engineering for Women and is intended for educational and research purposes.

