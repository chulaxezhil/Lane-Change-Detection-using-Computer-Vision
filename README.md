# Lane Change Detection

A computer vision-based system for detecting vehicle lane changes from road video using **Python and OpenCV**. The project combines lane boundary detection with motion analysis using **Dense Optical Flow** to estimate vehicle movement and identify potential lane changes.

## Overview

Lane changes are an important component of road and driver behavior analysis. This project processes video frames to detect lane boundaries and analyze vehicle motion across consecutive frames.

The system uses image preprocessing, lane detection, and optical flow-based motion analysis to estimate movement patterns from a video stream.

## Features

* Lane boundary detection from road video.
* Dense optical flow-based motion estimation.
* Frame-by-frame video processing.
* Image preprocessing for improved detection.
* Motion magnitude analysis.
* Real-time visualization of detected lanes and motion.
* Configurable detection thresholds.

## Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **Matplotlib**

## Computer Vision Techniques

### 1. Image Preprocessing

Input video frames are converted to grayscale and processed using techniques such as:

* Gaussian Blur
* Canny Edge Detection
* Morphological operations

These operations help reduce noise and extract useful visual information from the road scene.

### 2. Lane Detection

Lane boundaries are detected using edge information and the **Probabilistic Hough Line Transform (HoughLinesP)**.

Detected line segments are filtered based on their slope and position to identify relevant lane markings.

### 3. Dense Optical Flow

The project uses **Farneback Dense Optical Flow** to estimate pixel-level motion between consecutive frames.

Optical flow provides information about:

* Direction of movement
* Motion magnitude
* Changes in vehicle position across frames

The estimated motion information is then analyzed to identify movement patterns associated with lane changes.

## Processing Pipeline

```text
Input Video
     ↓
Frame Extraction
     ↓
Image Preprocessing
     ↓
Lane Boundary Detection
     ↓
Dense Optical Flow
     ↓
Motion Estimation
     ↓
Threshold-based Analysis
     ↓
Lane Change Visualization
```

## Methodology

1. Capture frames from the input road video.
2. Convert frames into grayscale representations.
3. Apply Gaussian smoothing to reduce image noise.
4. Detect edges using the Canny edge detector.
5. Detect lane boundaries using Hough Line Transform.
6. Calculate dense optical flow between consecutive frames using the Farneback method.
7. Calculate motion magnitude and analyze the resulting motion vectors.
8. Apply configurable thresholds to distinguish significant movement.
9. Visualize lane boundaries and motion information on the processed video.

## Optical Flow

The project uses OpenCV's Farneback implementation:

```python
cv2.calcOpticalFlowFarneback()
```

The algorithm estimates dense motion vectors for pixels between consecutive frames. These vectors are used to analyze the direction and magnitude of movement within the scene.

## Project Structure

```text
Lane-Change-Detection/
│
├── README.md
├── lane_change_detection.ipynb
├── input/
│   └── sample_video.mp4
│
├── output/
│   └── processed_video.mp4
│
└── requirements.txt
```

> The actual file names and folder structure can be modified according to the repository.

## Installation

Clone the repository:

```bash
git clone https://github.com/chulaxezhil/Lane-Change-Detection.git
cd Lane-Change-Detection
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Or install the main libraries directly:

```bash
pip install opencv-python numpy matplotlib
```

## Usage

1. Place the input road video in the designated input directory.
2. Open the Jupyter Notebook:

```bash
jupyter notebook
```

3. Run the notebook cells sequentially.
4. Provide the input video when prompted or update the configured video path.
5. The system processes the video and visualizes the detected lane boundaries and motion information.

## Results

The system provides visual output containing:

* Detected lane boundaries.
* Motion information derived from optical flow.
* Frame-by-frame motion analysis.
* Lane change detection based on configured motion conditions.

## Limitations

The current implementation is sensitive to real-world conditions such as:

* Camera movement.
* Lighting variations.
* Road curvature.
* Occluded or poorly visible lane markings.
* Vehicle motion within the frame.
* Complex traffic scenes.

Optical-flow-based motion estimation can also detect significant movement from vehicles that are not actually changing lanes. Further improvements are required to distinguish vehicle-specific motion from overall scene motion.

## Future Improvements

* Integrate vehicle detection using YOLO or another object detection model.
* Track individual vehicles across consecutive frames.
* Combine vehicle tracking with optical flow for more reliable lane-change detection.
* Add perspective transformation and bird's-eye-view analysis.
* Improve robustness under different lighting and weather conditions.
* Evaluate the system using a labeled lane-change dataset.
* Develop a quantitative evaluation framework using precision, recall, and F1-score.

## Learning Outcomes

Through this project, I gained practical experience in:

* Computer vision and image processing.
* Video frame processing using OpenCV.
* Dense optical flow and motion estimation.
* Lane detection using Hough Transform.
* Image preprocessing and noise reduction.
* Parameter and threshold tuning.
* Debugging and evaluating computer vision pipelines.

## Author

**Ezhil Arasan M**

* GitHub: https://github.com/chulaxezhil
* LinkedIn: https://www.linkedin.com/in/ezhil-arasan-m-251616259
