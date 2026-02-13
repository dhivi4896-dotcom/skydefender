## SKYDEFENDER
## ALGORITHM
1.Start the SkyDefender AI system and load the YOLOv8 model.

2.Input a surveillance image for object detection.

3.Detect objects (intruders) using the AI model.

4.Select a leader drone randomly from available drones.

5.Display detection results and mission success, then stop.

## PROGRAM 
```
from ultralytics import YOLO
import random
print("Military SkyDefender System Activated...")
model = YOLO("yolov8n.pt")
results = model("drone1.jpg", show=True)
intruder_detected = False
for r in results:
    for box in r.boxes:
        cls = int(box.cls[0])
        label = model.names[cls]
        if label in ["airplane", "helicopter"]:
            intruder_detected = True
if intruder_detected:
    print("Unauthorized Drone Detected in Airspace!")
    defence_drones = ["Defender-1", "Defender-2", "Defender-3"]
    leader = random.choice(defence_drones)
    print("Deploying Military Defence Drone:", leader)
    print("Target Locked.")
    print("Mission Successful.")
else:
    print("Airspace Clear. No Unauthorized Drone Detected.")
```

## SAMPLE IMAGE
![drone1](https://github.com/user-attachments/assets/86958b7b-10e1-4074-bc99-f25dc3842891)

## OUTPUT
<img width="617" height="144" alt="Screenshot 2026-02-13 171148" src="https://github.com/user-attachments/assets/bd618482-40d6-4de6-86c1-eeed61523340" />
<img width="1920" height="1008" alt="Screenshot 2026-02-13 161302" src="https://github.com/user-attachments/assets/e1e4212b-bd6b-4fbf-8487-6b6fb2735f77" />

## RESULT
The SkyDefender AI system successfully detects objects using the YOLOv8 model and simulates an autonomous drone defense response. The program identifies potential intruders from an input image and processes the detection with good speed and accuracy. One drone is automatically selected as the leader to handle the mission. The system demonstrates basic AI-based surveillance and decision-making capability. This validates the concept of an intelligent swarm drone defense prototype.
