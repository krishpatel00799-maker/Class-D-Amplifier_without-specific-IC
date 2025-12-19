# Class-D-Amplifier_without-specific-IC
Performed a Class D Amplifier with the use of 555 timer and Opamp
# Discrete Class-D Audio Amplifier (EasyEDA)

## Overview
This project implements a **basic discrete Class-D audio amplifier** designed using **EasyEDA**.  
The objective of this project is to understand the **working principle of Class-D amplification**
using fundamental components such as a 555 timer, op-amp comparator, MOSFET switching stage,
and LC output filter — without using a dedicated Class-D amplifier IC.

This design is intended for **learning and educational purposes**.

---

## Block-Level Operation
The amplifier follows the standard Class-D signal flow:

Audio Input  
→ High-frequency carrier generation (555 Timer)  
→ PWM generation using op-amp comparator  
→ MOSFET switching stage  
→ LC low-pass filter  
→ Speaker output

---

## Circuit Description

### 1. PWM Carrier Generator
- **IC Used:** NE555
- The 555 timer is configured as an astable oscillator to generate a high-frequency carrier signal.
- This carrier is used as the reference waveform for PWM generation.

### 2. Comparator Stage
- **IC Used:** LM324
- The op-amp is used as a comparator.
- The audio signal is compared with the carrier waveform to generate a **PWM signal**
whose duty cycle varies according to the audio amplitude.

### 3. Switching Stage
- **MOSFET Used:** IRLZ34 (Logic-level N-channel MOSFET)
- The PWM signal drives the MOSFET, which operates in **switching mode (ON/OFF)**.
- This stage provides high efficiency compared to linear amplifiers.

### 4. Output LC Filter
- **Inductor:** 10 µH  
- **Capacitor:** 0.47 µF
- The LC low-pass filter removes the high-frequency PWM components and reconstructs the audio signal.

### 5. Load
- **Speaker / Buzzer (Low-power)**
- Intended for demonstration and testing, not high-power audio output.

---

## Design Tool Used
- **Schematic & PCB Design:** EasyEDA

All design files are maintained in their **native EasyEDA formats**, along with exported
PDF/images for easy review.

---

## Files in This Repository
