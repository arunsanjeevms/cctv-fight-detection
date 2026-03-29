# Smart CCTV: Real-Time Person Detection & Close Contact Alert

This project implements a smart CCTV monitoring system using Python, OpenCV, and Ultralytics YOLOv8. It connects to an IP Camera via RTSP, detects people in real-time, and flags abnormal proximity (potential physical altercations or close contact) using spatial heuristics.

## Features

* **Real-Time Person Detection:** Uses the lightweight YOLOv8 Nano (`yolov8n.pt`) model for fast, accurate human detection.
* **Proximity/Fight Alerting:** Calculates the distance between detected individuals and triggers a visual alert (red bounding boxes and screen text) if they get uncharacteristically close to one another based on relative bounding box width.
* **Anti-Lag Threading Architecture:** Runs the RTSP stream reading in a separate background thread. This keeps the OpenCV buffer completely empty, preventing the infamous "grey screen smearing" or corrupted frames caused by network packet build-ups when AI inference takes longer than frame transmission.
* **Stable TCP Stream:** Forces OpenCV/FFmpeg to use TCP instead of UDP for the RTSP stream, ensuring packet integrity and drastically reducing network-related frame glitching.

## Prerequisites

* Python 3.8+
* An IP Camera with an accessible RTSP stream (e.g., Hikvision, Dahua, Tapo, etc.) or an RTSP stream simulator.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/smart-cctv-detection.git
   cd smart-cctv-detection
   ```

2. Install the required Python dependencies:
   ```bash
   pip install opencv-python ultralytics
   ```

## Usage

1. Open `cctv.py` in your preferred text editor or IDE.
2. Update the `rtsp_url` variable with your camera's actual RTSP stream URL, including the username, password, IP address, and stream path:
   ```python
   rtsp_url = "rtsp://username:password@your_camera_ip:554/stream1"
   ```
   *(Pro-tip: If you encounter network latency, try using the camera's sub-stream, usually located at `/stream2`)*
3. Run the script:
   ```bash
   python cctv.py
   ```
4. A window will pop up showing the live feed. Press `Esc` while the window is focused to stop the stream and close the program safely.

## How the "Fight/Close Contact" Logic Works

Flawless fight detection usually requires complex pose estimation algorithms processing multiple frames over time. To keep this system lightweight so it can run smoothly on standard CPUs, it uses a fast **proximity-based heuristic**:

1. It calculates the center `(cx, cy)` of every detected person on the screen.
2. It measures the pixel distance between every pair of people.
3. It determines the average width of the bounding boxes of the two people.
4. If the distance between their centers is less than `70%` of their average width, the system assumes they are in intense physical contact (e.g., fighting, hugging, or tackling) and triggers the threat alert instantly.

## License

MIT License. Feel free to use, modify, and distribute this project. 
