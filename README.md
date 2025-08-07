# Face-Recognition-Attendance-System
This Python-based software is used to mark attendance automatically using facial recognition technology. It is developed using OpenCV, Tkinter GUI, LBPH algorithm, and Haar Cascade Classifier.

## 📁 Project Structure

Face Recognition Software/

├── attendance Report/ ← exported .csv reports

├── data/ ← face samples (dataset images)

├── Images/ ← UI images / icons

├── database/ ← Excel / mysql database

├── Attendance.xlsx ← generated live attendance sheet

├── train.py ← trains LBPH recognizer

├── face_recognization.py ← recognizes faces & mark attendance

├── main_file.py ← main dashboard GUI

├── student.py ← student management window

├── attendance.py ← import/export attendance

├── developer.py / help.py ← extra info windows

├── haarcascade_frontalface_default.xml ← opencv pretrained model

└── README.md ← (this file)

🚀 **Key Features**

✅ Real-Time Face Detection & Recognition
✅ Secure Login Panel (Username + Password for Admin login)
✅ Graphical Home Dashboard with following modules:

**Student Details**

Add / Update / Delete student information (ID, Roll No, Name, Dept., etc.)

Capture photo samples (dataset) via webcam

Clear form data

**Train Photos Samples**

Train face samples using LBPH

Generates classifier.xml model

**Take Attendance** (Live Face Recognition)

Detects & identifies students

Automatically marks attendance with Date & Time

Unknown person highlighted in RED

**Attendance Repor**t

Save attendance to Excel (.xlsx) file

Import existing attendance sheets

Export daily report as CSV file

**Developer Page**

Displays project developer information

**Help Desk**

Shows support email for query

**Exit System**

Close the application securely

🔧 **Technologies**

Python 3.13.4

OpenCV

Tkinter

NumPy

CSV / Excel

Haarcascade XML

📁 **Project Workflow**

Admin login → Dashboard

Register students → Capture photo samples → Train model

Start Face Recognition → Attendance auto-marked

Import/Export attendance sheet for reports

View developer info, chatbot help, or exit system

🔄 **Working Flow (Step-by-Step Process)**

**Dashboard** – **Main Window**
<img width="1366" height="768" alt="1 (2)" src="https://github.com/user-attachments/assets/38aa3034-1e9a-4207-b782-a103ea6ffa8a" />


After login, the home dashboard appears with multiple buttons/features:

Student Details, Train Data, Face Detector, Photos, Attendance, Developer, Help Desk, Exit.

**Student Details Form**
<img width="1366" height="768" alt="1 (4)" src="https://github.com/user-attachments/assets/3b500967-09a4-4a98-a59f-608094bdb995" />

Clicking on “Student Details” opens a form where user can enter Student ID, Name, Roll No., Department, etc.

Functional buttons are available: Save, Update, Delete, Reset, Add Photo Sample.

**Photo Sample Capture**
<img width="1366" height="768" alt="1 (5)" src="https://github.com/user-attachments/assets/efbd3f56-2ed5-4cc9-9b8f-74add136dcd8" />


Clicking on “Add Photo Sample” or “Upload Photo Sample” activates the webcam and captures approximately 100 face images of the student.

These images are stored in the data/ folder automatically.

**Train Data**
<img width="1366" height="768" alt="1 (7)" src="https://github.com/user-attachments/assets/6a058272-4230-4a12-9519-33478b2deb4f" />


“Train Data” uses the LBPH algorithm to train the model using captured face samples.

After training, a model file named classifier.xml is generated.

**Face Detector**

Clicking “Face Detector” opens a live video stream that performs face detection only (without recognition).

**Face Recognition & Attendance**
<img width="1366" height="768" alt="1 (10)" src="https://github.com/user-attachments/assets/b175b3dd-a975-4ae2-8dc0-333067110731" />

“Face Recognition” opens the camera and identifies faces using the trained model:

If face matches → Green box + shows Name, Roll No, Dept, & ID → Attendance automatically saved into Excel file.

If face does not match → Red box + displays Unknown Person.

**Photos (Dataset View)**
<img width="1366" height="768" alt="1 (11)" src="https://github.com/user-attachments/assets/82968420-65d7-4419-9190-04524d2c9bf0" />


“Photos” button opens a window displaying all the captured face samples present in the data/ folder.

**Attendance Window**
<img width="1366" height="768" alt="1 (12)" src="https://github.com/user-attachments/assets/b4d729c8-1e1b-43b3-a571-b1116a97b203" />


“Attendance” opens a new window with buttons: Import, Export, Reset.

The system imports attendance from Attendance.xlsx and displays data in table format.

**Export CSV Report**
<img width="1366" height="768" alt="1 (14)" src="https://github.com/user-attachments/assets/c0f601b5-7e45-44a1-8cd2-3d68390be692" />


Clicking Export saves the current attendance report as a .csv file for that day.

**Developer Details**
<img width="1366" height="768" alt="1 (18)" src="https://github.com/user-attachments/assets/7fc19225-0223-417f-88a3-292723846548" />

“Developer” button shows a pop-up window displaying the developer’s name and contact information.

**Help Desk**
<img width="1366" height="768" alt="1 (19)" src="https://github.com/user-attachments/assets/6b185ce2-b7de-401c-b763-df8f3d490647" />

“Help Desk” provides an email address so that users can contact if they face any issues.

**Exit System**

“Exit” button safely closes the entire application after confirmation.

👨‍💻 **Developer**

Er. Amit Kumar

Email: akayengineer@gmail.com
