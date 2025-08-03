
# 🥩 MeatQuality Pro - Real-Time Raw Meat Quality Assurance App

**MeatQuality Pro** is a real-time, non-destructive mobile application that uses advanced deep learning and computer vision techniques to classify the quality of raw meat (beef, chicken, fish) and visualize the results using Augmented Reality (AR). The system empowers consumers and vendors to assess meat freshness instantly using just a smartphone.

---
## 🚀 Functional Requirements

The following modules define the core functionalities of the **Raw Meat Quality Classification System**:

---

### 📱 Mobile App Manager
- Serves as the primary user interface for users.
- Captures raw meat images via the mobile device camera.
- Uploads captured images to the server for backend processing.
- Displays the classification results with **Augmented Reality (AR)** visual overlays.
- Allows downloading of the final AR report.

---

### 🖼️ Image Processing
- Applies advanced computer vision techniques to pre-process images.
- Includes:
  - Contrast stretching
  - Resizing
  - Background removal
- Enhances image data for accurate model classification.

---

### 🍗 Meat Type Classification
- Automatically detects and classifies the meat type
- Supported meat categories:
  - **Chicken**
  - **Beef**
  - **Fish**

---

### 🕒 Real-Time Freshness Analysis
- Processes uploaded images in **real-time** to assess freshness.
- Utilizes deep learning models such as **FastCNN** and **ResNet** to ensure high accuracy.
  
---

### 🧪 Freshness Classification Output
- Provides freshness classification into the following levels:
  - **Fresh**
  - **Not Fresh**
  - **Spoiled**
- Each prediction is accompanied by a confidence score.

---

### 🧠 Augmented Reality Overlay
- AR visualization displays results directly on the meat image using bounding boxes.
- Includes confidence scores and classification labels.
- Enhances interpretability by simulating a real-time AR experience.

---

### 🧾 AR Report Generation
- Generates a downloadable PDF report that summarizes:
  - Predicted **Meat Type**
  - Assessed **Freshness Level**
  - **Detection Confidence**
  - Captured Image with **AR Annotations**!MeatQuality-Pro/
---
### Architecture Diagram
![Architecture Diagram](https://github.com/user-attachments/assets/45e8a42d-c2ab-4a86-94e1-fe9842c0861c)

---
### Layer Diagram
![Layer Diagram](https://github.com/user-attachments/assets/8b14fc1d-85ea-4e73-86a3-3b193ac1de45)


---
## 📸 Screenshots

![Meat Quality Results](https://github.com/user-attachments/assets/3b2d3dcd-a396-4724-a13a-bdfe0c0768a5) ![Login Page](https://github.com/user-attachments/assets/b7e6b00b-70ae-4be3-b5c0-92e04fbff60a)

![Login Page](https://github.com/user-attachments/assets/b7e6b00b-70ae-4be3-b5c0-92e04fbff60a)

---
Demo Video


https://github.com/user-attachments/assets/65613c58-1e67-4349-9103-c15e49244e17








