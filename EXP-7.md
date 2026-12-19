# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1122" height="1599" alt="WhatsApp Image 2026-12-19 at 2 27 29 PM" src="https://github.com/user-attachments/assets/4afe0213-14b3-4a63-92b6-0fc7221c07c4" />
<img width="1081" height="1600" alt="WhatsApp Image 2026-12-19 at 2 27 29 PM (1)" src="https://github.com/user-attachments/assets/1b2c64f1-8490-410a-941b-46a354da79da" />

# OUTPUT GRAPH :
<img width="1476" height="1600" alt="WhatsApp Image 2026-12-19 at 12 23 21 PM (2)" src="https://github.com/user-attachments/assets/7b6ef067-34cc-4c8c-9664-d19a6d33a098" />

# RESULT :
The FIR filter was designed using Rectangular window.
