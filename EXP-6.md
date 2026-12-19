# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
<img width="1341" height="1599" alt="WhatsApp Image 2026-12-19 at 2 26 03 PM" src="https://github.com/user-attachments/assets/0cb711e8-eec9-444e-ac8f-bada3dda68dc" />
<img width="1068" height="1600" alt="WhatsApp Image 2026-12-19 at 2 26 07 PM" src="https://github.com/user-attachments/assets/269de720-857d-44a5-ae0b-01b14d9b07e9" />
<img width="1217" height="1600" alt="WhatsApp Image 2026-12-19 at 2 26 08 PM" src="https://github.com/user-attachments/assets/8dfa84fa-3b9b-44d5-88cf-8500cdfde454" />

# OUTPUT GRAPH :
<img width="1320" height="1600" alt="WhatsApp Image 2026-12-19 at 12 23 21 PM (1)" src="https://github.com/user-attachments/assets/963c02e2-040d-4750-96d3-0e7c44f6e1b2" />

# RESULT:
A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
