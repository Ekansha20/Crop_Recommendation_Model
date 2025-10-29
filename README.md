🌾 Crop Recommendation and Identification System
🧠 Machine Learning + Deep Learning for Smart Agriculture

This project integrates Machine Learning (ML) and Deep Learning (CNN) models to assist farmers in making data-driven decisions.
It recommends the best crop to grow based on soil and climate parameters and can also identify crops from images using a trained CNN model.

🚀 Features

Crop Recommendation Model (Phase 1)
Suggests the most suitable crop based on soil nutrients (N, P, K), temperature, humidity, pH, and rainfall.

Crop Identification Model (Phase 2)
Uses a Convolutional Neural Network (CNN) to classify uploaded crop images.

Integrated Dashboard (Phase 3)
A simple web-based interface to input soil data, upload images, and view predictions interactively.

🧩 Tech Stack

Python

Pandas, NumPy, Matplotlib, Seaborn

Scikit-learn (for ML model)

TensorFlow / Keras (for CNN model)

Streamlit / Flask (for web dashboard)

Google Colab (for training with GPU)

📊 Dataset Sources

Crop Recommendation Dataset (Kaggle)

Crop Image Dataset (CropDeep / PlantVillage)

🧠 Model Files
Model	File Name	Description
| Model                     | File Name                              | Description                             |
| ------------------------- | -------------------------------------- | --------------------------------------- |
| Crop Recommendation Model | `crop_recommendation_model.pkl`        | Trained ML model for crop suggestions   |
| Label Encoder             | `label_encoder.pkl`                    | Encodes crop names                      |
| Crop Recognition Model    | `crop_recognition_model_simplified.h5` | CNN model for crop image classification |
