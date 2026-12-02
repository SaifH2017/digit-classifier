# Handwritten Digit Classifier

A machine learning web application that classifies 8×8 handwritten digit images (0–9) using a scikit-learn `Pipeline` (`StandardScaler` + linear `SVC`) trained on the UCI Digits dataset, deployed with Streamlit Community Cloud.

## Live App
- **Hosted URL:** https://digit-classifier-wqhsmjfs6d8cncvqs2rxev.streamlit.app/

## Project Structure
- `WEEK14/training.py` — Trains, evaluates, and serializes the scikit-learn pipeline.
- `WEEK14/digit_pipeline.joblib` — Pre-trained scaler and linear SVM model artifact.
- `WEEK14/app.py` — Streamlit web interface for inspecting held-out test images and running predictions.
- `WEEK14/requirements.txt` — Python dependencies for cloud deployment.
