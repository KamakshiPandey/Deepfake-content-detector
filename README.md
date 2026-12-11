# 🎭 Deepfake Content Detector

<p align="center">
  <b>An AI-powered approach to analyzing digital media and identifying potential deepfake manipulation.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/OpenCV-Video%20Processing-green?logo=opencv" alt="OpenCV">
  <img src="https://img.shields.io/badge/Librosa-Audio%20Analysis-orange" alt="Librosa">
  <img src="https://img.shields.io/badge/Project-Academic-purple" alt="Academic Project">
</p>

---

## 📌 About The Project

**Deepfake Content Detector** is a Python-based media analysis project that examines audio and visual characteristics of digital videos to identify potential manipulation.

The system processes video frames, extracts audio, analyzes signal characteristics, and evaluates audio-video synchronization to identify possible inconsistencies.

It provides a graphical user interface (GUI) through which users can upload videos and view analysis results.

## ✨ Key Features

- 🎥 **Video Processing** – Extracts and processes frames from input videos.
- 🎵 **Audio Extraction** – Extracts audio streams for analysis.
- 📊 **Audio Analysis** – Examines audio signal characteristics and statistical features.
- 🖼️ **Visual Analysis** – Processes video frames to extract relevant information.
- 🔄 **Synchronization Analysis** – Evaluates audio-video correlation and synchronization lag.
- 🖥️ **Interactive GUI** – Provides a user-friendly interface for video analysis.
- 📄 **Analysis Reports** – Displays important statistics and processing results.

## 🛠️ Tech Stack

| Technology | Application |
|:---|:---|
| Python | Core development |
| OpenCV | Video processing and frame extraction |
| NumPy | Numerical computations |
| Librosa | Audio signal analysis |
| SoundFile | Audio file handling |
| Matplotlib | Data visualization |
| Tkinter | Graphical user interface |
| FFmpeg | Audio extraction and media processing |

## 📂 Project Structure

```text
Deepfake-content-detector/
│
├── gui.py
├── main.py
├── src/
│   ├── preprocessing/
│   │   ├── audio_processor.py
│   │   └── video_processor.py
│   │
│   ├── analysis/
│   │   └── ...
│   │
│   └── ...
│
├── requirements.txt
├── .gitignore
└── README.md
```

> Note: The structure above is illustrative. Update it to match the actual repository.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/KamakshiPandey/Deepfake-content-detector.git
```

### 2. Navigate to the Project Directory

```bash
cd Deepfake-content-detector
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install FFmpeg

FFmpeg is required for extracting audio from video files.

- Download: [FFmpeg Official Website](https://ffmpeg.org/download.html)
- Extract the downloaded archive.
- Add the FFmpeg `bin` directory to your system PATH.

### 5. Run the Application

```bash
python gui.py
```

## 🔍 Working Methodology

The system follows these major processing stages:

1. **Input Video:** The user selects a video file through the GUI.
2. **Video Preprocessing:** Frames are extracted and processed using OpenCV.
3. **Audio Preprocessing:** The audio stream is extracted using FFmpeg.
4. **Feature Extraction:** Relevant audio and video characteristics are calculated.
5. **Synchronization Analysis:** Correlation between audio and video features is evaluated.
6. **Result Generation:** Analysis statistics and synchronization observations are displayed.

## 📈 Analysis Parameters

| Parameter | Description |
|:---|:---|
| Audio Length | Duration of the extracted audio |
| Audio Mean | Average audio feature value |
| Audio Standard Deviation | Variation in audio features |
| Video Length | Duration or feature sequence length |
| Video Mean | Average video feature value |
| Video Standard Deviation | Variation in video features |
| Maximum Correlation | Highest observed audio-video correlation |
| Best Lag | Lag corresponding to the maximum correlation |

## 🚀 Future Enhancements

- Integration of deep learning-based deepfake detection models.
- Facial manipulation and artifact detection.
- Advanced temporal consistency analysis.
- Audio-visual feature fusion.
- Confidence-based classification and detailed reports.
- Support for additional video formats.

## ⚠️ Limitations

The current audio-video synchronization analysis identifies potential inconsistencies but does not independently establish whether a video is genuine or manipulated.

Reliable deepfake classification requires additional validated detection models and evaluation on suitable datasets.

## 👩‍💻 Author

**Kamakshi Pandey**

B.Tech – Computer Science and Engineering

[![GitHub](https://img.shields.io/badge/GitHub-KamakshiPandey-181717?style=for-the-badge&logo=github)](https://github.com/KamakshiPandey)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>

<p align="center">
  <i>Academic Major Project | Deepfake Content Detection</i>
</p>
