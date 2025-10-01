# Real-Time-Object-Detection-with-YOLOv5-and-Streamlit
This project implements a real-time object detection application that leverages the YOLOv5 pre-trained model, OpenCV for video capture, and Streamlit for an interactive web interface. The app can detect objects live from your webcam feed or from uploaded images and video files, showing bounding boxes and labels on detected objects.
Features
Real-time detection using webcam

Image upload and detection

Video upload and detection with frame-by-frame processing

Adjustable confidence and IoU thresholds via sidebar controls

User-friendly Streamlit interface for easy interaction

Installation
Clone the repository:

text
git clone <repository_url>
cd <repository_name>
Install dependencies:

text
pip install streamlit ultralytics opencv-python numpy
Usage
Run the app locally using Streamlit CLI:

text
streamlit run app.py
Open the provided local URL in a browser (typically http://localhost:8501).

How to Use
Select the mode: Webcam, Image, or Video.

For webcam mode, click “Start Webcam” to begin live detection.

For images and videos, upload your file and see detection results with bounding boxes.

Adjust confidence and IoU sliders in the sidebar to tune detection sensitivity.

Learning Outcome
This project provides hands-on experience building and deploying real-time AI models using state-of-the-art object detection technology integrated with modern web UI frameworks.
