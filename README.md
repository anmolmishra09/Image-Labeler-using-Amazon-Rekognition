🖼️ Image Labeler using Amazon Rekognition

This project is a Python-based image labeling application that uses Amazon Rekognition to detect and display labels for objects, scenes, and concepts in an image.

📁 Project Structure
Image-Labeler-using-Amazon-Rekognition-main/
│── image_labeler.py        # Main Python script to detect labels
│── requirements.txt       # Required Python packages
│── example_image.png      # Sample image for testing
│── README.md              # Project documentation

🚀 Features

Detects objects, scenes, and activities in images

Uses AWS Rekognition API

Returns label names with confidence scores

Simple and beginner-friendly Python script

⚙️ Requirements

Python 3.x

AWS Account with Rekognition enabled

AWS Access Key & Secret Key

Install dependencies:

pip install -r requirements.txt

🔑 AWS Setup

Create an IAM user in AWS

Enable Amazon Rekognition access

Get:

Access Key

Secret Key

Configure AWS credentials:

aws configure


Or directly inside the script using boto3.

▶️ How to Run

Place your image in the project folder

Open terminal in the project directory

Run:

python image_labeler.py

🧪 Example Output
Detected labels:
- Person (99.2%)
- Laptop (98.7%)
- Table (96.4%)

🛠️ Built With

Python

AWS Rekognition

Boto3

👨‍💻 Author

Anmol Mishra
Computer Science & Engineering Student
Aspiring Software Developer
