# Real-Time-Face-Recognition
A real-time face recognition system built with OpenCV and Keras, capable of detecting faces using Haar Cascades and recognizing individuals through a trained deep learning model. The project includes scripts for data collection, preprocessing, and live face recognition using an IP camera feed.
Features
* Real-time face detection using Haar Cascade Classifier
* Face dataset collection from webcam/IP camera
* Image preprocessing and grayscale conversion
* CNN-based face recognition model
* Model training using Keras and TensorFlow
* Save and load trained model (`final_model.h5`)

---
Project Structure

```bash
Face-Detection-System/
│── collect_data.py
│── consolidated_data.py
│── face_detection.py
│── final_model.h5
│── haarcascade_frontalface_default.xml
│── images/
│── clean data/
```

---

Technologies Used

* Python
* OpenCV
* NumPy
* TensorFlow / Keras
* Matplotlib
* Pickle

---

Working Process

1️⃣ Data Collection

The `collect_data.py` file captures face images from webcam/IP camera and stores 100 face samples.

2️⃣ Data Preprocessing

The `consolidated_data.py` file:

* Reads collected images
* Resizes images to `100x100`
* Converts images to grayscale
* Stores processed images and labels using Pickle

3️⃣ Model Training

The `face_detection.py` file:

* Loads processed dataset
* Encodes labels
* Builds CNN (LeNet-style architecture)
* Trains the model
* Saves trained model as `final_model.h5`

---

CNN Architecture

```text
Input Layer (100x100x1)
↓
Conv2D + ReLU
↓
MaxPooling
↓
Conv2D + ReLU
↓
MaxPooling
↓
Flatten
↓
Dense Layer
↓
Output Layer (Softmax)
```

---

Installation

Clone the repository:

```bash
git clone https://github.com/your-username/face-detection-system.git
cd face-detection-system
```

Install dependencies:

```bash
pip install opencv-python numpy matplotlib tensorflow keras
```

---

Run the Project

Step 1: Collect Face Data

```bash
python collect_data.py
```

Step 2: Preprocess Dataset

```bash
python consolidated_data.py
```

Step 3: Train Model

```bash
python face_detection.py
```

