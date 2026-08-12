# PawScan — Cat & Dog AI

PawScan is an AI-powered web application that analyzes uploaded images and predicts whether the image contains a **Dog, Cat, or Other** using the **VGG16 ImageNet** model.

## Features

- Upload images by browsing or drag-and-drop.
- Supports JPEG, PNG, WEBP, and GIF images.
- Displays the predicted animal and confidence level.
- Shows separate Dog and Cat scores.
- Displays the top 5 ImageNet predictions.
- Shows model and inference-time information.
- Provides error handling and a retry option.
- Responsive frontend design.

## Tech Stack

### Backend
- Python
- Flask
- Flask-CORS
- TensorFlow
- VGG16
- Pillow
- NumPy

### Frontend
- HTML
- CSS
- JavaScript

The backend uses VGG16 with ImageNet weights for image classification. fileciteturn2file0L10-L16

## Project Structure

```text
PawScan/
├── app.py
├── index.html
├── requirements.txt
└── README.md
```

## How It Works

1. The user uploads an image through the frontend.
2. JavaScript sends the image to the Flask `/predict` endpoint.
3. The backend preprocesses the image to **224 × 224**.
4. VGG16 analyzes the image.
5. Dog and Cat probabilities are calculated.
6. The application determines the final label and confidence level.
7. The result is returned as JSON and displayed on the frontend.

The backend accepts image uploads up to **10 MB** and supports JPEG, PNG, WEBP, GIF, and JPG MIME types. fileciteturn2file0L28-L40

## API Endpoints

### `GET /`

Serves the frontend `index.html`. fileciteturn2file0L168-L170

### `GET /health`

Returns the application and model status.

Example response:

```json
{
  "status": "ok",
  "model": "VGG16-ImageNet",
  "ready": true
}
```

### `POST /predict`

Accepts an uploaded image using the form field:

```text
file
```

Returns information such as:

- Label
- Confidence
- Confidence level
- Dog score
- Cat score
- Top 5 predictions
- Inference time

The prediction route validates the uploaded file before running classification. fileciteturn2file0L183-L239

## Installation

### 1. Install Python

Make sure Python is installed on your system.

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Required packages include Flask, Flask-CORS, TensorFlow, Pillow, and NumPy. fileciteturn2file1L1-L5

## Run the Application

Start the Flask backend:

```bash
python app.py
```

The server runs on:

```text
http://localhost:1323
```

The backend is configured to run on port `1323`. fileciteturn2file0L243-L250

Then open the frontend in your browser through the Flask application.

## Frontend

The frontend is named **PawScan** and provides an image upload interface with preview, loading state, prediction results, confidence indicators, and top-5 ImageNet results. fileciteturn2file2L141-L212

The frontend sends uploaded images to:

```text
http://localhost:1323/predict
```

fileciteturn2file2L215-L233

## Model

PawScan uses:

**VGG16 + ImageNet weights**

The model classifies the image using ImageNet predictions and then groups relevant ImageNet classes into Dog and Cat scores. fileciteturn2file0L55-L59 fileciteturn2file0L77-L110

## Notes

- The first model startup may take time while VGG16 weights are loaded.
- The application is intended for image classification and is not a medical or professional diagnostic system.
- Keep the Flask backend running while using the frontend.
