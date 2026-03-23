<img width="1056" height="541" alt="image" src="https://github.com/user-attachments/assets/19956597-d3d0-4bf5-a66b-3b6356aa419b" />Explainable AI for Lung Disease Diagnosis from Chest X-ray Images
📌 Project Overview

This project focuses on developing an advanced Deep Learning framework to support the diagnosis of lung diseases from Chest X-ray (CXR) images.

The system classifies images into three main categories:

COVID-19
Pneumonia
Normal

To address the "black-box" limitation of AI in healthcare, the project integrates Explainable AI (XAI) techniques, providing visual explanations that help clinicians understand model predictions.

🚀 Key Features
🔹 Optimal Architecture
Selected DenseNet-121 as the backbone model
Demonstrates better stability and generalization than ResNet-50 in medical imaging tasks
🔹 Advanced Fine-tuning Strategy
Learning rate: 1e-5
Unfroze last 100 layers
Batch Normalization layers kept frozen
🔹 Explainable AI (XAI)
Integrated Grad-CAM for visual explanations
Highlights important regions such as:
Ground-glass opacities (COVID-19)
Lung infiltrates (Pneumonia)
🔹 Robust Data Preprocessing
Applied extensive data augmentation:
Rotation
Flipping
Brightness adjustment
Improves generalization and reduces overfitting
📊 Experimental Results

Evaluated on an independent test set (3,178 images):

Metric	Value
Overall Accuracy	91.54%
Macro F1-Score	0.9143
COVID-19 Precision	0.9618
COVID-19 AUC	0.9934
Normal Recall	0.9627

📌 Generalization Test

Accuracy drop on external datasets: ~0.018
→ Indicates the model learns robust pathological features, not noise.
🛠 Tech Stack
Language: Python
Frameworks: TensorFlow, Keras
Libraries: OpenCV, NumPy, Matplotlib, Scikit-learn
🔬 Techniques Used
Convolutional Neural Networks (CNN)
Transfer Learning
Grad-CAM (Explainable AI)
⚠️ Limitations & Future Work
🔸 Current Limitations
Lower accuracy for early-stage disease detection
Difficulty distinguishing subtle patterns in mild cases
🔸 Future Improvements
Multi-label classification (e.g., Tuberculosis, Pleural Effusion)
Multimodal learning (combine clinical data + images)
Improve detection for early-stage abnormalities.
<img width="1057" height="507" alt="image" src="https://github.com/user-attachments/assets/9c4964dd-4b7f-4a0f-9970-42bb31957d36" />
<img width="1026" height="507" alt="image" src="https://github.com/user-attachments/assets/b9678209-74f9-475e-9e17-4eb6b4b807cf" />
<img width="1056" height="541" alt="image" src="https://github.com/user-attachments/assets/556305a1-f965-4c49-9523-f8be548a0e52" />

👤 Author
Do Khanh Thuan
🎓 Bachelor of Information Technology
📍 Nong Lam University (2022 - 2026)
📧 Email: thuan.dokhanh04@gmail.com

