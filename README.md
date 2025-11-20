***

<div align="center">

# 🎯 FaceSnap: Advanced Face Recognition Attendance System

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.10.0-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![YOLO](https://img.shields.io/badge/YOLO-Real--Time%20Detection-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)](https://pjreddie.com/darknet/yolo/)
[![Published](https://img.shields.io/badge/Published-Springer%20Nature-green?style=for-the-badge)](https://link.springer.com/chapter/10.1007/978-981-95-0493-0_22)
[![Conference](https://img.shields.io/badge/Conference-AI%20%26%20Applications%202025-blue?style=for-the-badge)](https://link.springer.com/chapter/10.1007/978-981-95-0493-0_22)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[📖 Research Paper](https://link.springer.com/chapter/10.1007/978-981-95-0493-0_22) -  [🚀 Quick Start](#-quick-start) -  [✨ Features](#-key-features) -  [📞 Support](#-contact--support)

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technical Specifications](#-technical-specifications)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Usage Guide](#-usage-guide)
- [Performance Metrics](#-performance-metrics)
- [Troubleshooting](#-troubleshooting)
- [Research Publication](#-research-publication)
- [Contributors](#-contributors)
- [Contact & Support](#-contact--support)


***
This is project of Facesnap ,

![Screenshot 2024-09-03 204048](https://github.com/user-attachments/assets/6162b78d-6395-49b0-b1c5-85018420d193)

![Screenshot 2024-09-03 204130](https://github.com/user-attachments/assets/644c4ba0-7281-46cc-90d7-f80090f798ae)

![Screenshot 2024-09-03 204144](https://github.com/user-attachments/assets/17ded56c-7efa-4356-b357-574454c9a838)

![Screenshot 2024-09-04 170343](https://github.com/user-attachments/assets/310c8f89-8d40-455c-8803-7887ccde7291)

![Screenshot 2024-09-04 170407](https://github.com/user-attachments/assets/cb52aa1a-8d88-4437-a9fc-4521ab070dc2)

![Screenshot 2024-09-04 170432](https://github.com/user-attachments/assets/91a0b608-7f21-4778-bebe-89571dff1244)

![Screenshot 2024-09-04 170456](https://github.com/user-attachments/assets/118a94e9-9a93-4f7f-aac5-9214be4a8625)

![Screenshot 2024-09-04 170519](https://github.com/user-attachments/assets/19a20108-2a7a-4ff5-a80d-784fde1059ea)

![Screenshot 2024-09-04 170529](https://github.com/user-attachments/assets/0e0d5216-3ac8-4a8d-9572-aececf6d9ea3)

![Screenshot 2024-09-04 170606](https://github.com/user-attachments/assets/24516a61-d500-4a37-8366-0a22dd6b24a9)

![Screenshot 2024-09-04 170626](https://github.com/user-attachments/assets/00d25663-4a1e-4b36-859b-a6ad75416c3a)


***

## 🔍 Overview

**FaceSnap** is a cutting-edge, vision-based attendance management system that leverages advanced facial recognition technologies including **CNN**, **YOLO**, and deep learning algorithms to automate student attendance with **95%+ accuracy** in optimal conditions.

### 🎓 Academic Recognition
This project has been **peer-reviewed and published** by **Springer Nature** in the **Artificial Intelligence and Applications Conference (November 2025)**, validating its technical excellence and real-world applicability.

### 🎯 Problem Statement
Traditional attendance systems are plagued by:
- ⏰ Time-consuming manual processes
- ❌ Human errors and proxy attendance
- 📝 Administrative overhead
- 🔒 Security vulnerabilities

FaceSnap eliminates these challenges with intelligent automation.

***

## ✨ Key Features

### 🚀 Core Capabilities

| Feature | Description | Performance |
|---------|-------------|-------------|
| **Real-Time Recognition** | Instant face detection and attendance marking | 85% time reduction |
| **Multi-Face Detection** | Process up to **30 faces simultaneously** | 100+ students/batch |
| **High Accuracy** | CNN-based recognition in optimal conditions | **99% accuracy** |
| **Low-Light Optimization** | Enhanced image processing for dark environments | ~85% accuracy |
| **Anti-Spoofing** | Liveness detection (blinking, facial movements) | Fraud prevention |
| **Dual-Phase Workflow** | Classroom + Doorway verification | Complete coverage |

### 🔬 Advanced Technologies

```mermaid
graph LR
    A[Camera Input] --> B[Haar Cascade Detection]
    B --> C[CNN Feature Extraction]
    C --> D[YOLO Real-Time Processing]
    D --> E[Face Encoding]
    E --> F[Database Matching]
    F --> G[Attendance Marking]
    G --> H[Cloud Storage]
```

- **🧠 Deep Learning Models**: CNN, YOLO, VGGFace, FaceNet
- **👁️ Emotion Detection**: Analyzes student engagement during attendance
- **🤖 AI Chatbot**: Built-in support for instant troubleshooting
- **🌍 Geolocation-Based**: Attendance only within designated zones
- **🔐 Multi-Factor Authentication**: Facial + voice recognition security
- **☁️ Cloud Integration**: Real-time data synchronization and reporting
- **📊 Advanced Analytics**: Customizable reports and insights

***

## 🏗️ System Architecture

### Two-Phase Attendance Workflow

#### Phase 1: Classroom Attendance
```python
# Teacher uploads group photos
Group Photo → Face Detection → Batch Processing → Attendance Marking
```

#### Phase 2: Doorway Verification
```python
# Real-time camera at entrance
Live Feed → YOLO Detection → Secondary Validation → Attendance Confirmation
```

### Technical Pipeline

1. **Student Registration**
   - High-resolution image capture
   - Feature extraction (Haar Cascades + CNN)
   - Data augmentation (rotation, brightness, cropping)
   - Face encoding (FaceNet/VGGFace)
   - Encrypted database storage

2. **Attendance Tracking**
   - Real-time face detection
   - Multi-face recognition (up to 30 faces)
   - Anti-spoofing verification
   - Automated attendance logging
   - Cloud synchronization

3. **Data Management**
   - CSV export functionality
   - Real-time updates
   - Backup & recovery
   - Role-based access control
   - Encryption & security

***

## 🔧 Technical Specifications

### Core Dependencies

```python
face-recognition==1.3.0      # Primary face recognition engine
dlib==19.24.5                # Machine learning toolkit
opencv-python==4.10.0.84     # Computer vision operations
numpy==2.0.1                 # Numerical computations
pillow==10.4.0               # Image processing
face_recognition_models==0.3.0
setuptools==72.1.0
wheel==0.43.0
click==8.1.7
colorama==0.4.6
```

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Python** | 3.8+ | 3.10+ |
| **RAM** | 4GB | 8GB+ |
| **Storage** | 2GB | 5GB+ |
| **Camera** | 720p | 1080p+ |
| **OS** | Windows 10, Ubuntu 18.04, macOS 10.14 | Latest versions |

### Performance Benchmarks

| Metric | Value |
|--------|-------|
| **Ideal Conditions Accuracy** | 99% (CNN, 4K resolution) |
| **Mixed Illumination Accuracy** | 90% |
| **Low-Light Accuracy** | ~85% |
| **Processing Speed** | 30 faces/frame |
| **Time Reduction** | 85% faster than manual |
| **False Positive Rate** | 0.2% (threshold 0.4) |
| **False Negative Rate** | 1% (threshold 0.4) |

***

## 📦 Installation

### Prerequisites

- **Python 3.10+** installed
- **Visual Studio Build Tools** with C++ (Windows only)
- **Webcam** (internal or external)

### Step-by-Step Setup

```bash
# 1. Clone the repository
git clone https://github.com/SurajKeCodes/Advanced_face_recognization_attendance.git
cd Advanced_face_recognization_attendance

# 2. Create virtual environment
python -m venv venv

# 3. Activate virtual environment

# Windows (Command Prompt)
.\venv\Scripts\activate

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# Linux/macOS
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt
```

### Manual Installation (if errors occur)

```bash
pip install face-recognition==1.3.0 dlib==19.24.5 face_recognition_models==0.3.0 numpy==2.0.1 opencv-python==4.10.0.84 pillow==10.4.0 setuptools==72.1.0 wheel==0.43.0 click==8.1.7 colorama==0.4.6
```

### Configuration

1. **Update Image Paths**: Replace all image paths in the code to match your system directory structure.

2. **Camera Setup**: Configure camera index in code (lines 70 and 116):
```python
video_capture = cv2.VideoCapture(0)  # Change 0 to 1 or 2 for external camera
```

***

## 🚀 Quick Start

### Running the Application

```bash
python login.py
```

Or click **Run** in your IDE (VS Code/PyCharm).

### Default Credentials

```
Username: facesnap
Password: facesnap
```

After successful login, you'll be redirected to the **FaceSnap Dashboard** where you can:
- ✅ Register new students
- ✅ Mark real-time attendance
- ✅ View attendance records
- ✅ Export data to CSV
- ✅ Manage student database

***

## 📖 Usage Guide

### 1️⃣ Student Registration

```python
# Navigate to Registration Module
→ Enter student name and roll number
→ Capture high-quality photo (press 'Q')
→ System automatically encodes facial features
→ Confirmation message displayed
```

### 2️⃣ Marking Attendance

**Classroom Mode:**
```python
→ Upload group photo
→ System detects all faces
→ Batch processing matches faces
→ Attendance automatically marked
```

**Doorway Mode:**
```python
→ Students pass entrance camera
→ Real-time YOLO detection
→ Secondary verification
→ Attendance confirmed
```

### 3️⃣ Exporting Data

```python
→ Select "Export" option
→ Choose date range (optional)
→ Select save location
→ Download CSV file
```

***

## 📊 Performance Metrics

### Accuracy Comparison

| Threshold | Accuracy | False Positive | False Negative | Use Case |
|-----------|----------|----------------|----------------|----------|
| **0.4** | 99% | 0.2% | 1% | Ideal conditions, large dataset |
| **0.5** | 98% | 0.5% | 1.5% | Balanced, varying conditions |
| **0.6** | 96% | 1% | 2% | Default, efficiency focus |

### Environmental Performance

| Condition | Accuracy | Notes |
|-----------|----------|-------|
| **Well-Lit** | 99% | Optimal performance |
| **Mixed Lighting** | 90% | Preprocessing applied |
| **Low Light** | ~85% | Contrast enhancement |
| **Partial Occlusion** | 82% | Glasses, hats handled |

### Comparative Analysis

FaceSnap outperforms existing systems in:
- ✅ Low-light performance (15% better than video-based systems)
- ✅ Anti-spoofing measures (liveness detection)
- ✅ Security features (encryption + multi-factor auth)
- ✅ Fraud prevention (blinking detection, face movements)

***

## 🐞 Troubleshooting

### Common Issues & Solutions

#### ❌ Library Installation Errors

```bash
# Verify installed packages
pip list

# Check for missing dependencies
pip install --upgrade pip
pip install -r requirements.txt --force-reinstall
```

#### ❌ dlib/wheel Build Failure (Windows)

**Solution:**
1. Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/)
2. During installation, select **"Desktop development with C++"**
3. Restart terminal and reinstall: `pip install dlib==19.24.5`

#### ❌ Camera Not Detected

**Solution:**
```python
# Try different camera indices
video_capture = cv2.VideoCapture(0)  # Try 0, 1, or 2

# Check camera permissions
# Windows: Settings → Privacy → Camera
# macOS: System Preferences → Security & Privacy → Camera
```

#### ❌ Image Path Errors

**Solution:**
- Ensure all image paths use forward slashes: `images/student_photo.jpg`
- Use absolute paths if relative paths fail
- Verify image directory exists

#### ❌ Low Recognition Accuracy

**Solution:**
- Ensure good lighting during registration
- Capture high-quality images (1080p+)
- Remove obstructions (glasses, hats) during registration
- Adjust threshold values in configuration

***

## 📖 Research Publication

### Citation

> **Pranav Ladole, Pratham Wankhade, Suraj Borkute, Harsh Banode, Yadnesh Umredkar**  
> *"FaceSnap: Revolutionizing Student Attendance with Advanced Facial Recognition"*  
> **Artificial Intelligence and Applications Conference**  
> Springer Nature, pp. 287–302, November 13, 2025  
> DOI: [10.1007/978-981-95-0493-0_22](https://link.springer.com/chapter/10.1007/978-981-95-0493-0_22)

### Keywords
`Attendance Management` -  `YOLO` -  `CNN` -  `Multi-Face Detection` -  `Transfer Learning` -  `Automation` -  `Real-time Processing`

### Abstract Highlights

- ✅ Vision-based one-shot attendance model
- ✅ CNN + YOLO deep learning architecture
- ✅ 95%+ accuracy in optimal conditions
- ✅ Emotion recognition capabilities
- ✅ Low-light image processing
- ✅ AI chatbot integration
- ✅ Anti-spoofing security measures

***

## 👥 Contributors

### Development Team

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/SurajKeCodes">
        <img src="https://github.com/SurajKeCodes.png" width="100px;" alt="Suraj Borkute"/><br />
        <sub><b>Suraj Borkute</b></sub>
      </a><br />
      <sub>Lead Developer</sub>
    </td>
    <td align="center">
      <sub><b>Pranav Ladole</b></sub><br />
      <sub>Co-Developer</sub>
    </td>
    <td align="center">
      <sub><b>Pratham Wankhade</b></sub><br />
      <sub>Co-Developer</sub>
    </td>
    <td align="center">
      <sub><b>Harsh Banode</b></sub><br />
      <sub>Co-Developer</sub>
    </td>
    <td align="center">
      <sub><b>Yadnesh Umredkar</b></sub><br />
      <sub>Co-Developer</sub>
    </td>
  </tr>
</table>

### Academic Supervisor
**Dr. Anup Gade**  
*Guide & Mentor*

***

## 📞 Contact & Support

<div align="center">

### 🤝 Need Help? We're Here!

[![Email](https://img.shields.io/badge/Email-surajborkute.tech%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:surajborkute.tech@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Suraj%20Borkute-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suraj-borkute-87597b270)
[![GitHub](https://img.shields.io/badge/GitHub-SurajKeCodes-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SurajKeCodes)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Message%20Now-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/919518772281)  
**Call:** +91 9518772281


</div>

***

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

***

## 🌟 Acknowledgments

Special thanks to:
- 👨‍🏫 **Dr. Anup Gade** and Assistant **Prof. Nilesh Nagrale** for invaluable guidance
- 📚 **Springer Nature** for publishing our research
- 💻 Open-source community for tools and libraries

***

## 🚀 Future Enhancements

- [ ] Integration with institutional ERP systems
- [ ] Mobile app (iOS/Android) for remote monitoring
- [ ] Predictive analytics for student engagement
- [ ] Multi-language support
- [ ] Voice-based attendance verification
- [ ] Integration with smart classroom systems
- [ ] Advanced emotion analytics dashboard

***

<div align="center">

### ⭐ Star this repository if you find it helpful!

**Made with ❤️ by the FaceSnap Team**
