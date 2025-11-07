🦺 Smart PPE Compliance System (YOLOv8 + DeepSORT)

Real-time helmet detection and PPE compliance tracker built with YOLOv8 and DeepSORT.
Tracks every worker individually, detects missing helmets, logs violations with timestamps, and shows analytics via a live dashboard.

🚀 Demo

🎥 Watch demo video





🧠 Features

⚡ Real-time Detection – YOLOv8 trained on head, helmet, person

🧍 DeepSORT Tracking – assigns stable IDs to each person

⏱️ Temporal Logic – flags NO_HELMET only after N consecutive frames

📸 Evidence Capture – saves snapshots + logs every violation to CSV

📊 Streamlit Dashboard – view statistics & image gallery live

🧭 ROI Zones (optional) – monitor only specific floor regions

💾 Output Video (optional) – record entire session with overlays

🧩 Architecture
Camera / Video
      │
      ▼
 YOLOv8 Detector ──► Bounding Boxes
      │
      ▼
 DeepSORT Tracker ──► Unique IDs per Person
      │
      ▼
 Compliance Logic ──► Helmet?  ⟶ OK/WARN/NO_HELMET
      │
      ├─► CSV Logger
      ├─► Snapshot Saver
      └─► Streamlit Dashboard

⚙️ Setup & Installation
git clone https://github.com/<your-username>/smart-ppe-detection-yolov8.git
cd smart-ppe-detection-yolov8

# Create and activate venv (Windows)
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

🧾 Requirements
ultralytics>=8.3.0
deep-sort-realtime>=1.3.2
opencv-python>=4.10.0.84
streamlit>=1.37.0
pandas>=2.2.0
numpy>=1.26.0
torch>=2.3.0
torchvision>=0.18.0

🧪 Train Your Model (optional)

If you want to retrain on custom PPE data (e.g., Roboflow Hard-Hat Workers):

yolo detect train data=data/data.yaml model=yolov8s.pt epochs=40 imgsz=640 device=0


Best weights will be saved at runs/detect/trainXX/weights/best.pt.

▶️ Run Detection

Test images or webcam:

yolo detect predict model=models/ppe_best.pt source=0 device=0

🧍‍♂️ Run Smart Compliance Tracker
python detect_track_compliance.py --model models/ppe_best.pt --source 0 --violation_frames 15 --device 0 --half


Options:

Flag	Description
--imgsz	Inference size (default 640)
--conf	Detection confidence (default 0.35)
--violation_frames	Frames to confirm NO_HELMET
--save_video	Record output to outputs/demo_out.mp4
--roi	ROI polygon e.g. "100,100;600,100;600,400;100,400"

Output:

📄 outputs/violations.csv

🖼️ outputs/snapshots/*.jpg

🎞️ (optional) outputs/demo_out.mp4

📊 Run the Dashboard
streamlit run dashboard.py


Shows:

Total events

Violations by type

Time-series chart

Live gallery of snapshots

📈 Model Metrics (example)
Metric	Score
mAP50	89.6%
Precision	91.3%
Recall	88.2%

(Add your own values from yolo detect val)

💡 How It’s Better Than Standard PPE Projects

Tracks individuals (not just frame-wise detection)

Uses temporal consistency → far fewer false positives

Includes dashboard, logging, and video evidence

Ready for edge deployment (FP16, fused model)

Modular — add vests, gloves, masks easily

🔮 Future Improvements

👕 Add vest / glove detection

⚙️ Low-light data augmentation

🔔 Telegram / Discord alerts

🖥️ Deploy Streamlit dashboard online (Heroku / Render)

⚡ Export to ONNX / TensorRT for Jetson edge devices

🧑‍💻 Author

Pakkiru Shashindra Reddy
AI & Cloud Engineering Enthusiast
📧 [your.email@example.com
]
💼 [LinkedIn / GitHub links]

🏁 License

MIT License — free for research & educational use.

🎯 Elevator Pitch (for interviews)

“I built a real-time PPE compliance system using YOLOv8 + DeepSORT that tracks each worker and automatically flags missing helmets using temporal logic.
It logs every event with timestamps, snapshots, and a Streamlit analytics dashboard — basically an AI safety monitoring solution ready for deployment.”

✅ Folder Snapshot
smart_ppe_detection/
├─ models/
│  └─ ppe_best.pt
├─ data/
│  └─ data.yaml
├─ outputs/
│  ├─ snapshots/
│  ├─ violations.csv
│  └─ demo_out.mp4
├─ detect_track_compliance.py
├─ dashboard.py
├─ requirements.txt
└─ README.md
