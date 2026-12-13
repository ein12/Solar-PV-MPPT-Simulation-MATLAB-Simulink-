# Solar-PV-MPPT-Simulation-MATLAB-Simulink

I have taken the power rating for the Solar PV as 250 W, with final V_OUT expected around 48V.

Control & System Logic Summary:

1. P&O MPPT (Vref Generation):
VPV and IPV pass through Unit Delay (1/z) blocks into the P&O MATLAB Function. At each discrete step, the algorithm computes power change (ΔP) and voltage change (ΔV) relative to the previous step. If power increases (ΔP > 0), it continues stepping Vref in the same voltage direction; if power decreases (ΔP < 0), it reverses Vref toward Vmp (~30 V) to track the maximum power point.

2. Discrete PI(z) Voltage Loop:
The voltage error e = VPV - Vref feeds a Discrete PI controller. Because increasing the boost duty cycle D draws more current and pulls VPV down toward Vref, positive Kp and Ki gains provide negative feedback, while output saturation ([0.05, 0.85]) prevents integrator windup and large duty-cycle swings.

3. Sawtooth PWM & Boost Converter Stage:
The saturated duty cycle D is compared (>) against a 200 kHz (5 µs period), [0, 1] sawtooth carrier, scaled to 5 V, and converted to double for the Simulink-PS gate driver. Switching the N-channel MOSFET across the 33 µH inductor and 470 µF input/output capacitors steps up the PV voltage to supply the 9.2 Ω resistive load.

4. Bus & Loop Conditioning:
Unit Delay (1/z) blocks break algebraic loops and align discrete sample times, while a Simulink bus groups measurement signals (VPV, IPV, PPV) for clean monitoring and scope capture.

V_OUT WAVEFORM

![V_OUT Waveform](Results/V_OUT.png)

VPV IPV_PPV_Waveform

![VPV IPV_PPV_Waveform](Results/Power_VPV_IPV_bus.png)
