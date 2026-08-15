# 🖐️ Hand Gesture Recognition using CNN

### Prodigy InfoTech — Machine Learning Internship | Task 4

## 📋 Overview

This project implements a **Convolutional Neural Network (CNN)** that classifies hand gestures from grayscale images, enabling intuitive human-computer interaction and gesture-based control systems. The model is trained on the **LeapGestRecog** dataset and recognizes **10 distinct hand gestures**.

## 🎯 Problem Statement

> Develop a hand gesture recognition model that can accurately identify and classify different hand gestures from image or video data, enabling intuitive human-computer interaction and gesture-based control systems.

## 📂 Dataset

- **Source:** [LeapGestRecog (Kaggle)](https://www.kaggle.com/gti-upm/leapgestrecog)
- **Classes (10 gestures):** `01_palm`, `02_l`, `03_fist`, `04_fist_moved`, `05_thumb`, `06_index`, `07_ok`, `08_palm_moved`, `09_c`, `10_down`
- **Structure:** 10 subjects (`00`–`09`), each performing all 10 gestures, ~200 images per gesture
- **Subset used:** Subjects `00`, `01`, `02` (6,000 images total) to keep training time practical

## 🛠️ Tech Stack

- **Python** 🐍
- **TensorFlow / Keras** — CNN model
- **OpenCV** — image preprocessing
- **NumPy** — array operations
- **Matplotlib** — visualization
- **scikit-learn** — evaluation metrics

## 🧠 Approach

1. **Data Exploration** — inspected folder structure, visualized sample images from each gesture class
2. **Preprocessing** — converted images to grayscale, resized to 64×64, normalized pixel values (0–1)
3. **Model Architecture** — a 3-block CNN (Conv2D + MaxPooling) followed by Dense layers with Dropout for regularization
4. **Training** — trained for 10 epochs using Adam optimizer and categorical cross-entropy loss

## 🔍 Key Finding: Data Leakage & Honest Evaluation

⚠️ An initial **random train/test split** gave a misleading **100% validation accuracy**. Investigation revealed this was due to **data leakage** — the dataset contains near-identical consecutive video frames per gesture, so a random split placed highly similar frames from the same recording session into *both* train and test sets.

✅ **Fix:** Re-evaluated using a **subject-wise split** — training on subjects `00` & `01`, testing entirely on subject `02` (a person the model never saw during training). This gave a more honest picture:

| Metric | Random Split (flawed) | Subject-wise Split (honest) |
|---|---|---|
| Validation Accuracy | ~100% | ~70–77% |

This drop reveals genuine **overfitting** to subject-specific patterns (hand size, lighting, camera angle) rather than true gesture generalization — a realistic and important insight for real-world deployment.

## 📊 Results & Insights

- Gestures with **visually similar static shapes** were most confused: `03_fist` ↔ `04_fist_moved`, `01_palm` ↔ `08_palm_moved` — since these differ mainly by *motion*, which a single static frame can't capture
- Visually **distinct** gestures — `07_ok`, `09_c`, `10_down` — achieved near-perfect accuracy
- Confusion matrix and classification report included in the notebook for full class-wise breakdown

## 🚀 Future Improvements

- Train on more subjects for better generalization
- Apply data augmentation (rotation, zoom, brightness)
- Use video/sequence-based models (e.g. LSTM + CNN) to capture motion between frames



- Internship: **Prodigy InfoTech** Machine Learning Track

---

⭐ If you found this project useful, feel free to star the repo!
