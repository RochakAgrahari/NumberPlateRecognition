Automatic Number Plate Recognition (ANPR) with YOLOv8 & EasyOCR
This repository contains a Python implementation for an end-to-end Automatic Number Plate Recognition (ANPR) system. It uses YOLOv8 for high-performance object detection (detecting vehicles and license plates) and EasyOCR for character recognition. To maintain consistency across video frames, the SORT (Simple Online and Realtime Tracking) algorithm is used to track vehicles.

🚀 Features
Vehicle Detection: Detects cars, trucks, and motorbikes using a pre-trained YOLOv8 model.

License Plate Localization: Uses a custom-trained YOLOv8 model specifically for license plates.

Vehicle Tracking: Assigns unique IDs to vehicles to ensure a license plate is linked to the correct car throughout the video.

OCR (Optical Character Recognition): Extracts alphanumeric text from license plates using EasyOCR.

Data Export: Saves all recognized data (Frame, Car ID, Bounding Boxes, Plate Text, and Confidence) into a CSV file.

Visualization: Overlays detection results and tracking IDs onto the video.

🛠️ Project Structure
main.py: The entry point for processing the video.

util.py: Contains helper functions for OCR, plate formatting, and CSV writing.

visualize.py: Script to generate a final video with the results overlaid.

add_missing_data.py: A utility to interpolate missing tracking data for smoother results.

requirements.txt: List of necessary Python libraries.

models/: Directory to store the pre-trained license_plate_detector.pt.

📦 Installation
Clone the Repository:

Bash
git clone https://github.com/computervisioneng/automatic-number-plate-recognition-python-yolov8.git
cd automatic-number-plate-recognition-python-yolov8
Install Dependencies:
It is recommended to use a virtual environment.

Bash
pip install -r requirements.txt
Setup SORT:
The SORT tracker needs to be downloaded separately. Clone the SORT repository and move the sort.py file into a folder named sort in this project directory.

Download Models:

Ensure you have the yolov8n.pt (automatically downloaded by Ultralytics).

Place your custom license_plate_detector.pt in the models/ folder.

🚦 Usage
1. Run the Detection Pipeline
Process the input video (sample.mp4) to detect and recognize plates.

Bash
python main.py
This will generate a test.csv containing the raw results.

2. Post-Processing
To fill in gaps where the tracker might have missed a frame, run:

Bash
python add_missing_data.py
This generates test_interpolated.csv.

3. Visualize Results
Generate the final video output with bounding boxes and text:

Bash
python visualize.py
📊 CSV Output Format
The system generates a CSV with the following columns:
| frame_nmr | car_id | car_bbox | license_plate_bbox | license_plate_bbox_score | license_number | license_number_score |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | [x1, y1, x2, y2] | [x1, y1, x2, y2] | 0.92 | ABC1234 | 0.88 |