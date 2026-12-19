# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :

<img width="1198" height="1600" alt="WhatsApp Image 2026-12-19 at 2 37 16 PM" src="https://github.com/user-attachments/assets/75dcd5d2-5809-45c3-b3b9-91528a052ddb" />

<img width="1216" height="1600" alt="WhatsApp Image 2026-12-19 at 2 37 16 PM (1)" src="https://github.com/user-attachments/assets/d51987f7-34ee-4a9d-9f73-43e01f6dfa2f" />

# OUTPUT GRAPH :

<img width="1456" height="1599" alt="WhatsApp Image 2026-12-19 at 12 23 24 PM" src="https://github.com/user-attachments/assets/46327e88-0b6c-4bbb-9c26-582b636ef461" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

