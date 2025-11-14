🌿 Detecting Plant Leaf Diseases Using Deep Learning

🚀 A Deep Learning–powered system for automated crop disease identification using Convolutional Neural Networks (CNNs) 


📌 Project Overview

Plant diseases affect crop health and agricultural productivity. Early detection is essential for preventing crop loss.

This project builds a CNN-based image classification system that identifies 25 different plant leaf diseases across crops such as:

🍎 Apple

🌽 Corn (Maize)

🍇 Grapes

🥔 Potato

🍅 Tomato

The model is trained on high-quality annotated leaf images and integrated with a Tkinter GUI for easy real-time prediction.

🎯 Key Features

✔️ End-to-end Deep Learning model trained using TensorFlow/Keras
✔️ 25 plant disease classes
✔️ Fully automated image preprocessing & augmentation
✔️ CNN architecture with BatchNorm & Dropout (high accuracy)
✔️ Real-time prediction using a Tkinter GUI
✔️ Supports single-image inference using .jpg/.png/.jpeg
✔️ Easily deployable & extendable for mobile or web
✔️ Clean modular code for training, testing & prediction

🧠 Model Architecture

A custom Convolutional Neural Network (CNN) with:

5× Convolution layers

Batch Normalization

MaxPooling layers

Flatten + Dense layers

Dropout (prevents overfitting)

Softmax output layer

Loss: Categorical Crossentropy
Optimizer: Adam
Accuracy Metric: Categorical Accuracy

📂 Dataset Structure

Ensure the dataset follows this structure:

dataset/
│
├── train/
│     ├── Apple___Apple_scab/
│     ├── Apple___Black_rot/
│     ├── ...
│     └── Tomato___Tomato_mosaic_virus/
│
└── test/
      ├── Apple___Apple_scab/
      ├── ...
      └── Tomato___Tomato_mosaic_virus/

🛠️ Installation

Clone the repository and install dependencies.

1️⃣ Clone the repo
git clone https://github.com/your-username/Detecting-Plant-Leaf-Diseases-Using-DL.git
cd Detecting-Plant-Leaf-Diseases-Using-DL

2️⃣ Install Python packages
pip install -r requirements.txt

Typical libraries used
tensorflow
keras
numpy
opencv-python
pillow
tkinter (built-in)

🏋️ Training the Model

Run the training script:

python train_model.py


This will:

✔ Load dataset
✔ Train the CNN
✔ Save the best model → models/best_model.h5
✔ Save full model → models/final_model.h5
✔ Export class mapping → models/class_map.json

🔍 Running Predictions (Single Image)

Use the following command:

python predict_image.py


Modify the image path inside the script:

path = 'leaf/sample_leaf.jpg'


Outputs:

Predicted class name

Confidence %

Top-3 probable diseases

🖥️ GUI Application (Tkinter Desktop App)

Launch the leaf disease detection GUI:

python leaf_gui.py

GUI Features:

Browse & load leaf images

Displays the leaf preview

Shows top-3 predicted diseases with confidence levels

Smooth & responsive interface (multithreaded)

📁 Project Folder Structure
Detecting-Plant-Leaf-Diseases-Using-DL/
│
├── train_model.py
├── predict_image.py
├── leaf_gui.py
│
├── models/
│     ├── final_model.h5
│     ├── best_model.h5
│     └── class_map.json
│
├── dataset/
│     ├── train/
│     └── test/
│
└── README.md

📊 Performance

Achieved strong accuracy using custom CNN

Uses image augmentation to reduce overfitting

Model generalizes well across 25 disease classes

Further accuracy can be gained by:

Increasing epochs

Using larger training datasets

Switching to Transfer Learning (MobileNetV2 / EfficientNet)

🚀 Future Enhancements

Deploy model as a web dashboard

Mobile app version (TensorFlow Lite)

Adding Grad-CAM visualization for model explainability

Real-time camera-based detection

🤝 Contributing

Contributions are welcome!

Fork the repo

Create a branch

Commit changes

Submit a pull request

📜 License

This project is licensed under the MIT License — free to use, modify, and distribute.

💬 Support

Have questions or need help?
Open an issue or contact the maintainer ✨

# demo images
<img width="1341" height="538" alt="Screenshot 2025-11-14 122257" src="https://github.com/user-attachments/assets/ff43d10a-733a-4188-98f0-696f1d6c4edf" />
<img width="1855" height="898" alt="Screenshot 2025-11-14 122239" src="https://github.com/user-attachments/assets/91b30855-4ede-4fb3-9238-6833fc282acd" />
<img width="1455" height="1003" alt="Screenshot 2025-11-14 122218" src="https://github.com/user-attachments/assets/8df82b29-9730-4b45-af9e-4aeb8b9dce80" />
<img width="1733" height="836" alt="Screenshot 2025-11-14 122339" src="https://github.com/user-attachments/assets/6b46eb7f-e972-494c-8d9b-41e3d7eb4189" />
<img width="1314" height="943" alt="Screenshot 2025-11-14 122442" src="https://github.com/user-attachments/assets/2957a22b-6aad-45bf-8fc3-403cc0bce7f3" />
<img width="1404" height="966" alt="Screenshot 2025-11-14 122449" src="https://github.com/user-attachments/assets/41c0d62a-cbaa-4f5e-92b2-41218bc316f1" />
