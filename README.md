# gaze-vision-assist-system-
A hands-free assistive system that lets visually and mobility-impaired users interact with their environment using eye gaze captured by a camera. Final-year B.Tech project, MGM University, Institute of Biosciences and Technology, Aurangabad (2026-27).

Results
Metric	Value
Gaze-detection accuracy	89%
Mean latency	98.4 ms
Selection method	1-second gaze dwell time

How it works
A camera captures the user's face and eyes in real time.
Eye gaze direction is estimated from the video frames.
When the gaze rests on a target for 1 second (dwell time), the system registers a selection and triggers the assigned action.

Tech stack
Python
OpenCV
NumPy



