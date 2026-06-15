# 🚗 ParkVision

### AI-Powered Parking Occupancy Detection & Analytics

ParkVision is a computer vision project that uses **YOLOv8** and **OpenCV** to detect vehicles, monitor parking occupancy, and count available parking spaces in real time.

## Features

- Real-time vehicle detection
- Parking occupancy monitoring
- Available slot counting
- Custom parking space selection
- Automatic data logging
- Hourly & daily parking analytics

## Tech Stack

- Python
- YOLOv8
- OpenCV
- NumPy
- Pandas
- Matplotlib

## Project Structure

```text
ParkVision/
├── testcount.py
├── parking_coordinate_selector.py
├── parking_data_logger.py
├── parking_data_analysis.py
├── parking_space_log.csv
├── parking1.mp4
├── parking_lot_image.png
├── yolov8s.pt
└── coco.txt
```

## Installation

```bash
git clone https://github.com/your-username/ParkVision.git
cd ParkVision

pip install ultralytics opencv-python numpy pandas matplotlib
```

## Usage

Run parking detection:

```bash
python testcount.py
```

Select parking coordinates:

```bash
python parking_coordinate_selector.py
```

Generate analytics:

```bash
python parking_data_analysis.py
```

## Applications

- Smart Parking Systems
- Universities & Campuses
- Shopping Malls
- Airports
- Smart Cities

## License

For educational and research purposes.

## Author

Developed using YOLOv8, OpenCV, and Python.
