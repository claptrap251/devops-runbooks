# Signal Processing Pipeline

## Overview

Raw RF signals from ground station receivers are digitized and processed to extract telemetry, navigation, and science data. This document covers the processing chain from IF samples to decoded data products.

## Processing Chain

### 1. Digitization
- IF center frequency: 70 MHz
- Sample rate: 200 Msps
- Bit depth: 12 bits (ADC)
- Nyquist bandwidth: 100 MHz

### 2. Carrier Tracking
- Phase-Locked Loop (PLL) for carrier recovery
- Loop bandwidth: 10-100 Hz (configurable per signal type)
- Handles Doppler shift up to ±50 kHz
- Residual carrier and suppressed carrier modes

### 3. Subcarrier Demodulation
- Sine-wave subcarrier at 1.024 MHz (typical)
- Costas loop for BPSK demodulation
- Symbol synchronization via early-late gate

### 4. Symbol Detection
- Matched filter for pulse shape
- Timing recovery via Gardner algorithm
- Soft decision output for FEC decoder

### 5. Forward Error Correction
- Convolutional code: rate 1/2, constraint length 7
- Turbo code: rate 1/6 for deep space missions
- LDPC: rate 7/8 for high-rate science data
- Viterbi / iterative decoding

### 6. Frame Assembly
- CCSDS frame synchronization
- Virtual Channel demultiplexing
- Packet extraction and routing

## Performance Metrics

| Metric | Target | Measured |
|--------|--------|----------|
| Bit Error Rate (coded) | < 1e-6 | ~1e-8 |
| Frame Loss Rate | < 0.1% | 0.02% |
| Lock Acquisition Time | < 10s | 3-5s |
| Doppler Tracking Range | ±100 kHz | ±100 kHz |

## Calibration

- System temperature (Tsys) measured hourly via noise diode injection
- Antenna gain calibrated monthly via radio source observation
- ADC linearity checked quarterly
- Timing synchronized to UTC via GPS disciplined oscillator (± 10ns)
