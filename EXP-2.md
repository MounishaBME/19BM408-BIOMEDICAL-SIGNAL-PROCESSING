# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1496" height="2692" alt="WhatsApp Image 2026-12-19 at 2 18 06 PM" src="https://github.com/user-attachments/assets/a2c1d2f4-3c71-480a-842a-318a21a737f0" />
<img width="1099" height="1600" alt="WhatsApp Image 2026-12-19 at 2 18 05 PM" src="https://github.com/user-attachments/assets/5cdf3592-f8a1-495d-b3f3-5f2d7bfdfcd8" />

# OUTPUT GRAPH :
<img width="812" height="1600" alt="WhatsApp Image 2026-12-19 at 12 23 18 PM (1)" src="https://github.com/user-attachments/assets/f8ca144a-cbbc-478c-866c-efb2cbaac496" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



