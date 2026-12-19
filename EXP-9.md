# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :

<img width="1209" height="1600" alt="WhatsApp Image 2026-12-19 at 2 34 02 PM" src="https://github.com/user-attachments/assets/64036663-2d38-4937-84c1-0014944153ac" />

<img width="1148" height="1600" alt="WhatsApp Image 2026-12-19 at 2 34 02 PM (1)" src="https://github.com/user-attachments/assets/b941fe48-d3b7-4185-9be4-93755fbce333" />


# OUTPUT GRAPH :
<img width="1174" height="1600" alt="WhatsApp Image 2026-12-19 at 12 23 22 PM (1)" src="https://github.com/user-attachments/assets/234ea49a-2334-460a-844f-ed061b6e7512" />

# RESULT :
The FIR filter was designed using Hanning window.
