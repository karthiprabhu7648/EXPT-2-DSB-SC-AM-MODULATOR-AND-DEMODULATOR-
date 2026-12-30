# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error,correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-30 at 1 26 13 PM" src="https://github.com/user-attachments/assets/21582448-43f6-440f-9e22-dc48ebd2f696" />



# CALCULATION
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-30 at 1 26 54 PM" src="https://github.com/user-attachments/assets/0bf55363-e0e1-4c94-93e4-b0b037206805" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-30 at 1 27 20 PM" src="https://github.com/user-attachments/assets/d6c84562-a959-45be-8f74-1ccf09004c0d" />


# MODEL GRAPH
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-30 at 1 27 40 PM" src="https://github.com/user-attachments/assets/172f752f-0b1f-4aef-94c2-f7139a7af5ee" />

# RESULT
Thus the modulation wave of a double side band suppressed carrier is generator and analised using scilab.
