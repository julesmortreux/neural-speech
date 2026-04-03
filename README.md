# Neural Speech - Voice-Controlled Quiz on Arduino

**Speech recognition neural network built from scratch and deployed on an Arduino Due microcontroller.**

An embedded AI system that listens to spoken answers ("un", "deux", "trois"), extracts audio features in real-time, classifies them through a neural network running entirely on the microcontroller, and drives a quiz game displayed on OLED screens.

Built as a final project for the Embedded Computing course at ECE Paris.

---

## How it works

1. User presses a button to start recording (1 second of audio)
2. The Arduino samples audio at 32 KHz via its ADC, applies a FIR low-pass filter, and downsamples to 8 KHz
3. The signal is split into 48 overlapping frames of 256 samples each
4. For each frame: pre-emphasis, Hamming window, FFT, and MFCC extraction (13 coefficients)
5. The 48x13 = 624 MFCC features are fed into a neural network (input -> hidden -> output)
6. The predicted word triggers the corresponding answer in the quiz

All processing happens on-chip. No PC, no cloud, no external inference.

---

## Signal Processing

### Pre-emphasis & Audio Capture

Raw audio signal captured by the MAX9814 microphone (top) and after pre-emphasis filter to boost high frequencies (bottom):

![Signal Pre-emphasis](docs/screenshots/signal-pre-emphasis.png)

### Mel Spectrogram

Frequency-domain representation of the audio signal using Mel-scale filterbank:

![Mel Spectrogram](docs/screenshots/mel-spectrogram.png)

### MFCC Extraction

13 Mel-Frequency Cepstral Coefficients extracted per frame - the features fed into the neural network:

<p align="center">
  <img src="docs/screenshots/mfcc-heatmap.png" width="48%" />
  <img src="docs/screenshots/mfcc-dct.png" width="48%" />
</p>

---

## Architecture

### On-device pipeline (Arduino Due)

![Arduino Flowchart](docs/screenshots/arduino-flowchart.png)

```
Microphone (MAX9814)
       |
       v
ADC @ 32 KHz (Timer interrupt)
       |
       v
FIR Low-Pass Filter (33 taps, cutoff 4 KHz)
       |
       v
Downsampling (32 KHz -> 8 KHz)
       |
       v
Frame Extraction (256 samples, 164 hop)
       |
       v
Pre-emphasis -> Hamming Window -> FFT (256-point)
       |
       v
MFCC Extraction (13 coefficients x 48 frames)
       |
       v
Neural Network (624 -> 10 -> 3, sigmoid activation)
       |
       v
Predicted Word -> Quiz Logic -> OLED Display + LEDs
```

### Training pipeline (Python, offline)

![Training Pipeline](docs/screenshots/training-pipeline.png)

Weights are pre-trained on a dataset of 100+ audio samples, then exported as C arrays and hardcoded into the Arduino sketch.

---

## Neural Network

The network is a fully connected feedforward architecture, implemented from scratch in C:

| Layer | Size | Activation |
|-------|------|-----------|
| Input | 624 (48 frames x 13 MFCCs) | - |
| Hidden | 10 neurons | Sigmoid |
| Output | 3 neurons (one per word) | Sigmoid |

Forward propagation runs entirely on the ARM Cortex-M3 (84 MHz, 96 KB RAM).

---

## Hardware

| Component | Role |
|-----------|------|
| Arduino Due (ARM Cortex-M3, 84 MHz) | Main processing unit |
| MAX9814 Microphone | Audio input with auto gain |
| 2x SSD1306 OLED (128x64) | Display questions and answers |
| LEDs (green, red, yellow) | Feedback (correct/wrong/recording) |
| Push button | Trigger recording |

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | C/C++ (Arduino) |
| Board | Arduino Due (ARM Cortex-M3) |
| DSP | Custom FIR filter, FFT (arduinoFFT library) |
| AI | Feedforward neural network (from scratch) |
| Display | Adafruit SSD1306 (I2C) |
| Training | Python (offline, weights exported to C arrays) |

---

## Key Constraints

- **96 KB RAM** - Audio buffer (8000 floats), MFCC matrix (48x13), neural network weights and intermediate computations all must fit in memory simultaneously
- **Real-time processing** - Each FIR filter computation must complete in under 31 microseconds
- **No floating-point unit** - All float operations are software-emulated on the Cortex-M3
- **On-device inference** - The neural network must run on the Arduino itself, not on a connected PC

---

## Project Structure

```
neural-speech/
├── src/
│   └── neural_speech.ino    # Main sketch (470 lines)
│                              - ADC/DAC/Timer setup (register-level)
│                              - FIR filter + downsampling
│                              - MFCC extraction pipeline
│                              - Neural network (forward propagation)
│                              - Quiz game logic + OLED display
├── docs/screenshots/          # Signal processing visualizations
└── README.md
```

---

## Authors

**Jules Mortreux** & team - ECE Paris, ING3 (Embedded Computing).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jules-mortreux-960421292/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/julesmortreux)
