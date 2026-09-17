# Personal Protective Equipment (PPE) Detection using YOLO

This repository contains a real-time Personal Protective Equipment (PPE) detection system built using the **YOLO (You Only Look Once)** object detection framework and OpenCV. The system is designed to monitor video feeds or images to detect safety gear compliance in industrial and construction settings.

---

## 📌 Features

* **Real-time Video Processing:** Run detection on live webcam streams or pre-recorded video files.
* **PPE Class Detection:** Detects essential safety equipment, including:
  * Hard Hats / Helmets
  * Safety Vests
  * Masks / Face Shields
  * Persons / Construction Workers
* **Custom Model Integration:** Supports custom-trained YOLO weights (`.pt` or `.weights`) for specific workplace safety requirements.

---

## 🛠️ Prerequisites & Installation

### 1. Requirements
* Python **3.8+**
* `pip` package manager

### 2. Setup

Clone the repository and install the dependencies:

```bash
# Clone the repository
git clone [https://github.com/harshavardhan-05/PPE-using-yolo.git](https://github.com/harshavardhan-05/PPE-using-yolo.git)
cd PPE-using-yolo

# Extract source files from the archive
unzip PPE-main.zip
cd PPE-main

# Install dependencies
pip install ultralytics opencv-python cvzone torch torchvision
🚀 Usage
Add Model Weights: Place your trained model file (e.g., ppe.pt or best.pt) in the root directory or weights/ folder.

Run Detection:

Bash
python main.py
Configuration: Open main.py to adjust confidence thresholds, change input video paths, or switch between webcam and file streams.

📂 Project Structure
Plaintext
PPE-using-yolo/
├── PPE-main.zip          # Source archive
├── weights/              # Trained YOLO weights (.pt)
├── Videos/               # Sample input video files
├── main.py               # Main execution script
└── README.md             # Project documentation
🤝 Contributing
Contributions and feedback are welcome! Feel free to open an issue or submit a pull request.

📝 License
Distributed under the MIT License.
