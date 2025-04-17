# Base Concept
 Calculation done below order
 1. Remove the DC offset in all signal.
 2. RMS Amplitude of voltage, current signal.
 3. Calculate RMS Voltage, Current
 4. With modulation method, calculate the phase
 5. Now derive the complex impedance value

<img src="img/DSP_concept1.png" alt="image" style="width:500px;height:auto;">

>Reference from TI [TIDA-060029](https://www.ti.com/lit/ug/tidueu6b/tidueu6b.pdf)

# Amplitude & Phase calculation
## Synchronous Demodulation - Phase
The voltages are acquired using a two channel differential ADC and processed in the following form. The following two steps can be implemented in software to obtain the magnitude and phase of any voltage to be measured in this application:
1. Modulation of the signal by multiplying the signal with a unity magnitude square wave of 0 degree phase and taking the average of the resulting signal ($V_1$).
<img src="img/DSP_concept2.png" alt="image" style="width:450px;height:auto;">
2. Modulation of the signal by multiplying the signal with a unity magnitude square wave of 90 degree phase and taking the average of the resulting signal ($V_2$).
<img src="img/DSP_concept3.png" alt="image" style="width:450px;height:auto;">

$\alpha = \tan^{-1} (\frac{V_2}{V_1})$ 
phase ‘$\alpha$’ of any signal V is estimated
# Signal Processing Method
----