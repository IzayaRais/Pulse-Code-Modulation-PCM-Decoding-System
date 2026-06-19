# Pulse Code Modulation (PCM) Decoding System

An academic research and design project developed for the **Communication Theory Laboratory (EECE 310)** at the **Military Institute of Science & Technology (MIST)**. This project implements a hardware-based Pulse Code Modulation (PCM) encoder and decoder system, complemented by software-based MATLAB and Simulink simulations.

---

## 📋 Academic Context & Team Details

*   **Institution:** Military Institute of Science & Technology (MIST)
*   **Department:** Electrical, Electronic and Communication Engineering (EECE)
*   **Course:** Communication Theory Laboratory (EECE 310)
*   **Batch:** EECE-20 (Section A)
*   **Team Name:** TEAM-Decoding
*   **Submission Date:** March 12, 2025

### Group Members
| Name | Student ID | Role |
| :--- | :---: | :--- |
| **Md. Mahfuzur Rashid** | 202216042 | Hardware & PCB Design Lead |
| **MD. Mahidul Haque** | 202216043 | Report Compilation Lead |
| **Md. Monjurul Bashar Dipu** | 202216044 | Simulation & Validation Lead |
| **Md. Raisul Islam Ratul** | 202216049 | System Analysis Lead |
| **Md Faruk Muntasir Banna** | 202216204 | Documentation Support |

---

## 📖 Theoretical Background

**Pulse Code Modulation (PCM)** is the standard method for digitally representing analog signals. It captures the amplitude of an analog waveform at discrete intervals and converts it into a binary stream. A **PCM Decoder** reverses this process at the receiver side, reconstructing the original continuous analog signal.

```
       +------------------+     +--------------------+     +------------------+
       |   Analog Input   | --> |     Sampling       | --> |   Quantization   |
       +------------------+     +--------------------+     +------------------+
                                                                     |
       +------------------+     +--------------------+     +------------------+
       | Reconstructed Sig| <-- |  Low-Pass Filter   | <-- |    Decoding &    |
       +------------------+     | (Reconstruction)   |     |    Conversion    |
                                +--------------------+     +------------------+
```

### Key Mathematical Formulations

1.  **Quantization:**
    Quantization rounds continuous analog values to the nearest discrete level. The quantized signal $X_q[n]$ is given by:
    $$X_q[n] = Q(X[n])$$
    where $X[n]$ is the sampled signal and $Q$ is the quantization function.

2.  **Quantization Step Size ($\Delta$):**
    For an $n$-bit PCM system, the amplitude range is divided into $L = 2^n$ levels. The step size $\Delta$ is defined as:
    $$\Delta = \frac{V_{max} - V_{min}}{2^n - 1}$$
    where $V_{max}$ and $V_{min}$ are the maximum and minimum amplitudes, respectively.

3.  **Signal Reconstruction:**
    A low-pass filter (LPF) with a cutoff frequency at the Nyquist rate ($f_s / 2$) smoothens the stepped DAC output. Mathematically, the reconstructed signal $X_r(t)$ can be modeled using the sinc interpolation formula:
    $$X_r(t) = \sum_{n=-\infty}^{\infty} X_q[n] \cdot \text{sinc}\left(\frac{t - nT_s}{T_s}\right)$$
    where $T_s = 1/f_s$ is the sampling period.

---

## 🛠️ Hardware Implementation

The hardware architecture of the PCM system comprises a **Modulation Circuit (Transmitter)** and a **Demodulation Circuit (Receiver)**.

### IC Components
*   **ADC (Analog-to-Digital Converter):** Samples the continuous analog input signal and quantizes it into digital levels.
*   **74LS373 (Octal D-type Transparent Latch):** Holds/buffers the digital states from the ADC output.
*   **74151 (8-Line to 1-Line Data Selector/Multiplexer):** Serializes the parallel bits for transmission.
*   **7404 (NOT Gates):** Logic inversion for timing and synchronization signals.
*   **4040 (12-Stage Binary Ripple Counter):** Generates clock division/addressing signals.
*   **74HC595 (8-Bit Shift Register):** Receives serial data and deserializes it back to parallel at the decoder side.
*   **74HC161 (Presettable 4-Bit Binary Counter):** Handles decoding state progression.
*   **DAC (Digital-to-Analog Converter):** Reconstructs the raw staircase analog voltage from the binary inputs.
*   **Low-Pass Filter (LPF):** Active analog filter designed to eliminate high-frequency harmonics and output a smooth continuous wave.

---

## 🎨 Visual Designs & Schematics

### 1. Proteus Circuit Schematic
The overall schematic diagram containing the modulation and demodulation sections designed in Proteus:
![Proteus Schematic](Figures/Proteous_circuit.png)
*(Refer to the project file: [ADCpart.pdsprj](Proteous/ADCpart.pdsprj))*

### 2. PCB Layout (Double-Sided)
The physical trace layout showing the red (top layer) and blue (bottom layer) routing for the modulation and demodulation circuits:
![PCB Layout Trace](Figures/PCB_Layout.png)

### 3. 3D PCB Render
The 3D visualization of the assembled board with DIP IC components, terminal blocks, capacitors, and resistors:
![PCB 3D Render](Figures/PCB_3D_Render.jpg)

---

## 💻 Software & Simulink Simulations

In addition to physical hardware design, the system was simulated in MATLAB and Simulink. The simulation workspace contains files to evaluate the performance of PCM encoding/decoding on both pure sine waves and standard audio/voice inputs.

### Simulink Models
*   **`sinwave.slx`**: Dedicated model for testing PCM encoding and decoding on a continuous sine wave.
*   **`project.slx`**: Main system model supporting audio (MP3) inputs, showing quantization steps, bit transmission, and reconstruction filters.

### Simulation Walkthrough & Output Waveforms

Below are screenshots of the Simulink system blocks and their corresponding output displays:

| Description | Waveform / Model Image |
| :--- | :---: |
| **PCM Sine Wave Encoding & Decoding Block Diagram** | ![Simulink Sine Model](Figures/Sine_PCM_Encoding_decoding.drawio.png) |
| **Simulink Audio Model Setup** | ![Simulink Audio Model](Figures/MP3_simulink.drawio.png) |
| **Voice Signal Simulation Setup** | ![Simulink Voice Model](Figures/Screenshot%202025-03-11%20235521.png) |
| **Voice Signal Input vs. Reconstructed Output** | ![Voice Output Waveforms](Figures/Screenshot%202025-03-12%20000454.png) |
| **Sine Signal Simulation Setup** | ![Simulink Sine Setup](Figures/Screenshot%202025-03-12%20001832.png) |
| **Sine Signal Input vs. Reconstructed Output** | ![Sine Output Waveforms](Figures/Screenshot%202025-03-12%20002128.png) |

---

## 🚀 Performance Metrics

### Advantages
*   **High Noise Immunity:** Digital signals are far easier to clean and amplify than analog waveforms, making PCM highly resistant to channel noise.
*   **Repeatability:** Regeneration of signals at repeater stations prevents noise accumulation over long distances.
*   **Digital Compatibility:** Reconstructed data integrates seamlessly into digital telephony, fiber optics, and DSP networks.

### Challenges
*   **Bandwidth Expansion:** Transmitting $n$-bit binary representations requires significantly larger bandwidth compared to direct analog transmission.
*   **Quantization Noise:** The rounding off of sample amplitudes introduces a fundamental error (quantization noise), which can only be reduced by increasing the bit depth ($n$).
*   **Clock Synchronization:** Receiver shift registers must remain perfectly in phase with the transmitter's clocks to ensure bits are read correctly.

---

## 📂 Project Repository Structure

```
PCM-Decoding-EECE310/
├── .gitignore
├── README.md
├── Figures/
│   ├── PCB_Layout.png              # Double-sided PCB trace design
│   ├── PCB_3D_Render.jpg           # Assembled 3D PCB render
│   ├── Proteous_circuit.png        # Full Proteus schematic
│   ├── PCM_Encoding_decoding.png   # Block diagrams
│   └── Screenshot...               # Simulink models & waveforms
├── Proteous/
│   └── ADCpart.pdsprj              # Proteus simulation project
├── Simulink/
│   ├── project.slx                 # Simulink audio/MP3 model
│   └── sinwave.slx                 # Simulink sine wave model
└── Reeport/
    ├── Grp6_PCM Decoding.pdf       # Compiled technical report
    └── ...                         # Draft documents and table of contents
```

---

## 🎓 References
1. *Principles of Communication Systems* - Herbert Taub & Donald L. Schilling.
2. *Modern Digital and Analog Communication Systems* - B.P. Lathi & Zhi Ding.
3. EECE 310 Lab Manual, Department of EECE, Military Institute of Science & Technology.
