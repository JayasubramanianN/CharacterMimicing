Unity Character Mimicking
A real-time avatar pose tracking system integrating MediaPipe for human pose estimation with a Unity client for 3D avatar animation.
The system streams pose data from a Python server to Unity via UDP, mapping it to a Mixamo-rigged character in real time.

📦 Dependencies
Python (Server)
Python 3.9 – 3.11

MediaPipe – Pose detection

OpenCV – Video capture and processing

NumPy – Calculations and angle determination

socket – UDP data streaming to Unity

Unity (Client)
Unity 2021.3 LTS (recommended)

Mixamo character model (FBX) with humanoid rig

Custom C# scripts for UDP data reception and bone mapping

⚙️ Setup Instructions
1. Clone the Repository or Download the zip file
bash
Copy
Edit
git clone https://github.com/JayasubramanianN/CharacterMimicing.git
Or download the zip file and extract it.

2. Python Server Setup
bash
Copy
Edit
cd CharacterMimicing/Python
pip install mediapipe opencv-python numpy
python pose_server.py
Ensure your webcam is connected (or modify the script for video file input).

The server will start sending pose landmark data via UDP to Unity.

3. Unity Client Setup
Open the CharacterMimicing/Unity folder in Unity Hub.

Import your Mixamo rigged avatar prefab.

Attach MediapipeReceiver.cs to a GameObject to receive UDP data.

Attach MixamoController.cs to map landmarks to Mixamo bones.

Assign bone transforms (arms, legs, spine, head) in the Inspector.

Press Play — the avatar should mimic your movements in real time.

4. Challenges Faced
Coordinate Mapping – Converting MediaPipe camera-space coordinates to Unity world-space.

Bone Orientation & Rotation Calibration – Aligning joint rotations with Mixamo humanoid rig.

Mirroring & Root Rotation – Correcting flipped movements and stabilizing avatar direction.

Jitter Reduction – Smoothing pose data for natural motion.

5. Time Taken
Setup Python + Unity environments: ~1 hour

Python pose server (MediaPipe + OpenCV + UDP): ~1 hour

Unity client receives pose data and parses landmarks: ~45 minutes

Avatar retargeting (bone mapping, smoothing, root follow): ~1 Day

Fixes (mirroring, root rotation, head tilt, scale alignment): ~1 hour

📂 Repository
https://github.com/JayasubramanianN/CharacterMimicing