# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1230" height="1600" alt="WhatsApp Image 2026-12-19 at 2 33 13 PM" src="https://github.com/user-attachments/assets/7530720b-cd63-4255-ad88-944726f0a2b8" />
<img width="1038" height="1600" alt="WhatsApp Image 2026-12-19 at 2 33 14 PM" src="https://github.com/user-attachments/assets/49331fad-8be8-46aa-82e2-413b607dd3d6" />

# OUTPUT GRAPH :
<img width="1298" height="1600" alt="WhatsApp Image 2026-12-19 at 12 23 22 PM" src="https://github.com/user-attachments/assets/6053068c-a03d-4258-8973-4a6e88279ed3" />

# RESULT :
The FIR filter was designed using Hamming window .

