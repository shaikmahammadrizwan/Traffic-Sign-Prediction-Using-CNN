# 🚦 Traffic Sign Recognition Using CNN

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-blue)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Image%20Classification-green)

## 📌 Project Overview

This project focuses on developing a deep learning model to automatically recognize and classify traffic signs using a Convolutional Neural Network (CNN).

The model is trained using the German Traffic Sign Recognition Benchmark (GTSRB) dataset, which contains thousands of traffic sign images belonging to 43 different categories.

The project covers an end-to-end deep learning workflow, including dataset exploration, image visualization, image preprocessing, data augmentation, model training, performance evaluation and prediction on unseen images.

Traffic sign recognition has potential applications in autonomous vehicles, intelligent transportation systems and Advanced Driver Assistance Systems (ADAS).

## 🎯 Project Objectives

- Understand and analyze the traffic sign dataset.
- Visualize training, testing and reference images.
- Perform Exploratory Data Analysis (EDA).
- Preprocess images using resizing and normalization.
- Handle class imbalance using class weights.
- Apply data augmentation techniques.
- Build and train a Convolutional Neural Network.
- Evaluate model performance using classification metrics.
- Predict traffic signs from unseen images.
- Analyze incorrect predictions and model limitations.
- Save the trained model for future predictions.

## 📂 Dataset

**Dataset Name:** German Traffic Sign Recognition Benchmark (GTSRB)

**Project ID:** PRAICP-1002-TrafSignDetc

### Dataset Download

📥 [Download Traffic Sign Dataset – Google Drive](https://drive.google.com/file/d/1Pf46UX4g5b5fXEShR0dkg1bVG36aOrsm/view?usp=share_link)

### Dataset Information

| Dataset | Number of Records |
|---|---:|
| Training Images | 39,209 |
| Testing Images | 12,630 |
| Reference Images | 43 |
| Total Training and Testing Images | 51,839 |
| Number of Classes | 43 |
| Class IDs | 0–42 |
| Preprocessed Image Size | 32 × 32 × 3 |

### Dataset Structure

- **Train/** – Traffic sign images used for model training and validation.
- **Test/** – Unseen traffic sign images used for final evaluation.
- **Meta/** – Reference images representing traffic sign categories.
- **Train.csv** – Training image annotations.
- **Test.csv** – Testing image annotations.
- **Meta.csv** – Reference traffic sign information.

### Dataset Features

| Feature | Description |
|---|---|
| Width | Original image width |
| Height | Original image height |
| Roi.X1 | Region of interest left boundary |
| Roi.Y1 | Region of interest top boundary |
| Roi.X2 | Region of interest right boundary |
| Roi.Y2 | Region of interest bottom boundary |
| ClassId | Numerical traffic sign label |
| Path | Location of the image file |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical and image array processing |
| Pandas | Data manipulation and analysis |
| Matplotlib | Image and graph visualization |
| Seaborn | Statistical data visualization |
| Pillow (PIL) | Image loading and preprocessing |
| Scikit-learn | Data splitting and model evaluation |
| TensorFlow | Deep learning framework |
| Keras | Neural network development |
| JupyterLab | Project development environment |

## 🔄 Project Workflow

1. Business Understanding
2. Importing Required Libraries
3. Dataset Loading
4. Traffic Sign Image Visualization
5. Data Understanding and Cleaning
6. Exploratory Data Analysis
7. Image Preprocessing
8. Training and Validation Split
9. Handling Class Imbalance
10. Data Augmentation
11. CNN Model Building
12. Model Training
13. Model Evaluation
14. Traffic Sign Prediction
15. Error Analysis
16. Model Saving and Conclusion

## 📊 Exploratory Data Analysis

The following analyses were performed to understand the dataset:

- Training and testing dataset distribution.
- Traffic sign class distribution.
- Most and least frequent traffic sign categories.
- Image width and height distribution.
- Relationship between image dimensions.
- Correlation analysis of numerical image metadata.
- Missing values and duplicate record analysis.
- Visualization of all 43 traffic sign categories.
- Visualization of randomly selected training and testing images.

EDA helps identify class imbalance, variations in image dimensions and preprocessing requirements.

## 🖼️ Image Preprocessing

The following preprocessing techniques were applied:

- Loading images using Pillow.
- Converting images into RGB format.
- Resizing images to 32 × 32 pixels.
- Converting images into NumPy arrays.
- Normalizing pixel values from 0–255 to 0–1.
- Extracting corresponding class labels.
- Splitting training images into training and validation datasets.

Related image sequences were grouped together during validation splitting to reduce potential data leakage.

## 🔄 Data Augmentation

Data augmentation was applied to improve model generalization and reduce overfitting.

The augmentation techniques include:

- Random rotation.
- Random zoom.
- Horizontal translation.
- Vertical translation.

Horizontal flipping was avoided because it may change the meaning of directional traffic signs.

Class weights were also used to address imbalanced traffic sign categories.

## 🧠 CNN Model Architecture

A Convolutional Neural Network was implemented using TensorFlow and Keras.

| Layer | Configuration |
|---|---|
| Input Layer | 32 × 32 × 3 |
| Data Augmentation | Rotation, Zoom, Translation |
| Conv2D | 32 Filters, ReLU |
| Batch Normalization | Training Stabilization |
| Conv2D | 32 Filters, ReLU |
| MaxPooling2D | 2 × 2 |
| Dropout | 25% |
| Conv2D | 64 Filters, ReLU |
| Batch Normalization | Training Stabilization |
| Conv2D | 64 Filters, ReLU |
| MaxPooling2D | 2 × 2 |
| Dropout | 25% |
| Conv2D | 128 Filters, ReLU |
| Batch Normalization | Training Stabilization |
| MaxPooling2D | 2 × 2 |
| Dropout | 25% |
| Flatten | Feature Vector Conversion |
| Dense | 128 Neurons, ReLU |
| Batch Normalization | Training Stabilization |
| Dropout | 50% |
| Output Layer | 43 Neurons, Softmax |

### Model Configuration

| Parameter | Configuration |
|---|---|
| Algorithm | Convolutional Neural Network |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Sparse Categorical Cross-Entropy |
| Maximum Epochs | 30 |
| Batch Size | 64 |
| Output Activation | Softmax |
| Classification Type | Multiclass Classification |

### Callbacks Used

- **EarlyStopping:** Stops training when validation loss no longer improves.
- **ReduceLROnPlateau:** Reduces the learning rate when model improvement slows down.
- **ModelCheckpoint:** Saves the best-performing model based on validation loss.

## 📈 Model Evaluation

The trained CNN model is evaluated using the following performance metrics:

- Accuracy
- Weighted Precision
- Weighted Recall
- Weighted F1-Score
- Test Loss
- Classification Report
- Confusion Matrix
- Class-wise Accuracy

Training and validation accuracy and loss curves are visualized to understand model performance and identify potential overfitting.

The actual numerical evaluation results are available in the executed Jupyter notebook.

## 🚦 Traffic Sign Class Mapping

The GTSRB dataset contains 43 traffic sign classes, represented by numerical IDs from 0 to 42.

| Class ID | Traffic Sign |
|---:|---|
| 0 | Speed limit (20 km/h) |
| 1 | Speed limit (30 km/h) |
| 2 | Speed limit (50 km/h) |
| 3 | Speed limit (60 km/h) |
| 4 | Speed limit (70 km/h) |
| 5 | Speed limit (80 km/h) |
| 6 | End of speed limit (80 km/h) |
| 7 | Speed limit (100 km/h) |
| 8 | Speed limit (120 km/h) |
| 9 | No passing |
| 10 | No passing for vehicles over 3.5 tons |
| 11 | Right-of-way at next intersection |
| 12 | Priority road |
| 13 | Yield |
| 14 | Stop |
| 15 | No vehicles |
| 16 | Vehicles over 3.5 tons prohibited |
| 17 | No entry |
| 18 | General caution |
| 19 | Dangerous curve to the left |
| 20 | Dangerous curve to the right |
| 21 | Double curve |
| 22 | Bumpy road |
| 23 | Slippery road |
| 24 | Road narrows on the right |
| 25 | Road work |
| 26 | Traffic signals |
| 27 | Pedestrians warning |
| 28 | Children crossing |
| 29 | Bicycles crossing |
| 30 | Beware of ice or snow |
| 31 | Wild animals crossing |
| 32 | End of speed and passing limits |
| 33 | Turn right ahead |
| 34 | Turn left ahead |
| 35 | Ahead only |
| 36 | Go straight or right |
| 37 | Go straight or left |
| 38 | Keep right |
| 39 | Keep left |
| 40 | Roundabout mandatory |
| 41 | End of no passing |
| 42 | End of no passing for vehicles over 3.5 tons |

## 🔍 Traffic Sign Prediction

The trained model accepts a traffic sign image and performs the following operations:

1. Loads the input image.
2. Converts the image into RGB format.
3. Resizes the image to 32 × 32 pixels.
4. Normalizes pixel values.
5. Generates prediction scores using the CNN.
6. Identifies the class with the highest Softmax score.
7. Maps the predicted class ID to its traffic sign name.
8. Displays the image, predicted class and confidence score.

### Prediction Output

The prediction function displays:

- Original traffic sign image.
- Predicted class ID.
- Predicted traffic sign name.
- Confidence percentage.

Confidence represents the highest Softmax prediction score and does not guarantee that a prediction is correct.

## ⚠️ Error Analysis and Model Limitations

The model is trained to recognize only the 43 predefined traffic sign categories available in the GTSRB dataset.

During external image testing, a No Pedestrians sign was incorrectly classified as a Speed Limit (30 km/h) sign with a confidence score of 64.97%.

The No Pedestrians sign is not a standard category in the GTSRB dataset. Since the CNN performs closed-set classification, it selects one of its known categories even when presented with an unfamiliar traffic sign.

This demonstrates the importance of out-of-distribution detection and confidence-based rejection.

Other limitations include:

- Limited to 43 predefined traffic sign categories.
- Performance may vary under poor lighting, blur and adverse weather conditions.
- Unfamiliar traffic signs may be incorrectly classified.
- High confidence does not always indicate a correct prediction.
- The model classifies individual traffic sign images rather than detecting multiple signs in complete road scenes.
- Further testing is required before real-world safety-critical deployment.

## 💾 Model Saving

The trained model can be saved using the Keras model format.

Expected project output files include:

| File | Description |
|---|---|
| best_traffic_sign_model.keras | Best model based on validation loss |
| traffic_sign_cnn_model.keras | Final saved CNN model |
| class_names.json | Traffic sign class mapping |
| model_evaluation.csv | Model evaluation metrics |
| training_history.csv | Training and validation history |
| class_wise_accuracy.csv | Individual class performance |
| classification_report.csv | Detailed classification metrics |

The saved Keras model can be loaded for future predictions without retraining the entire neural network.

## 📁 Recommended Repository Structure

    Traffic-Sign-Recognition/
    │
    ├── Train/
    ├── Test/
    ├── Meta/
    │
    ├── Train.csv
    ├── Test.csv
    ├── Meta.csv
    │
    ├── Traffic_Sign_Recognition.ipynb
    ├── best_traffic_sign_model.keras
    ├── traffic_sign_cnn_model.keras
    ├── class_names.json
    ├── model_evaluation.csv
    ├── training_history.csv
    ├── class_wise_accuracy.csv
    ├── classification_report.csv
    ├── README.md
    └── requirements.txt

The dataset can be downloaded separately using the Google Drive link provided above.

## 🚀 Installation and Execution

### Step 1: Install Required Libraries

    pip install numpy pandas matplotlib seaborn scikit-learn pillow tensorflow jupyterlab

### Step 2: Download the Dataset

Download the dataset from the following link:

[Traffic Sign Recognition Dataset](https://drive.google.com/file/d/1Pf46UX4g5b5fXEShR0dkg1bVG36aOrsm/view?usp=share_link)

Extract the dataset and place the Jupyter notebook inside the extracted dataset directory.

### Step 3: Launch JupyterLab

    jupyter lab

### Step 4: Run the Notebook

Open Traffic_Sign_Recognition.ipynb and execute all cells sequentially.

### Step 5: Load the Saved Model

    import tensorflow as tf

    model = tf.keras.models.load_model(
        "best_traffic_sign_model.keras"
    )

### Step 6: Predict a Custom Image

Place a cropped traffic sign image inside the project folder.

After defining the preprocessing and prediction functions in the notebook, execute:

    predict_traffic_sign("my_sign.jpg")

The model will display the input image along with its predicted traffic sign category and confidence score.

## 🚘 Business Applications

- Autonomous vehicle research.
- Advanced Driver Assistance Systems (ADAS).
- Intelligent transportation systems.
- Automatic traffic sign recognition.
- Road safety monitoring research.
- Smart city transportation solutions.
- Computer vision-based driving assistance.

## 🔮 Future Enhancements

- Implement confidence-based rejection for uncertain predictions.
- Develop out-of-distribution detection techniques.
- Expand the dataset with additional traffic sign categories.
- Implement transfer learning using MobileNet, ResNet or EfficientNet.
- Develop real-time traffic sign detection using YOLO.
- Integrate live webcam and video-based recognition.
- Improve robustness under challenging environmental conditions.
- Deploy the model using Streamlit or Flask.
- Optimize the model for mobile and embedded devices.

## 📝 Conclusion

This project demonstrates the application of Deep Learning and Computer Vision to traffic sign recognition using a Convolutional Neural Network.

The project integrates dataset exploration, image preprocessing, data augmentation, CNN model development, performance evaluation and prediction into an end-to-end workflow.

The trained model recognizes traffic signs within the 43 predefined GTSRB categories. External image testing also highlights the limitations of closed-set image classification and the need for reliable unknown-class detection.

This project provides a foundation for further research in intelligent transportation systems, autonomous driving and computer vision applications.

## 📚 References and Acknowledgements

- [German Traffic Sign Recognition Benchmark (GTSRB)](https://github.com/houbensebastian/GermanTrafficSignBenchmarks)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras Documentation](https://keras.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [DataMites](https://datamites.com/) – Data Science Project Mentoring

## 👨‍💻 Author

Data Science | Machine Learning | Deep Learning | Artificial Intelligence | Computer Vision

---

⭐ If you find this project useful, consider giving the repository a star.
