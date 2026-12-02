# AI-Powered RF Signal Classifier

## Project Overview

This project aims to develop a real-time radio frequency (RF) signal classification system using software-defined radio (SDR), digital signal processing (DSP), and deep learning.

The system will use a convolutional neural network (CNN) trained on simulated and real-world complex I/Q samples to automatically identify modulation types.

## Objectives

- Generate mathematically accurate RF signals.
- Simulate noise and realistic communication channel conditions.
- Implement digital signal processing algorithms.
- Develop and train a convolutional neural network.
- Compare traditional signal classification methods against deep learning.
- Deploy the trained model for real-time SDR signal classification.

## Hardware

- RTL-SDR Blog V3
- Adjustable dipole antenna
- NVIDIA RTX 4060 desktop training environment
- AMD Ryzen 7 8840HS laptop deployment environment

## Software and Technologies

- Python
- NumPy
- SciPy
- Matplotlib
- PyTorch
- CUDA
- Scikit-learn
- ONNX Runtime

## Target Signal Classes

- Amplitude Modulation (AM)
- Frequency Modulation (FM)
- Binary Phase Shift Keying (BPSK)
- Continuous Wave / On-Off Keying (CW/OOK)
- Noise

## Performance Evaluation

- Classification accuracy
- Confusion matrices
- Accuracy versus signal-to-noise ratio
- Real-time inference latency
- Simulated versus real-world performance

## Development Roadmap

- [ ] Environment setup
- [ ] Mathematical signal generation
- [ ] RF channel simulation
- [ ] Dataset generation
- [ ] Neural network development
- [ ] Model training and optimization
- [ ] SDR hardware integration
- [ ] Real-time visualization
- [ ] Performance benchmarking

## Future Extensions

- Raspberry Pi edge AI deployment
- Neural network signal denoising
- Automated satellite reception
- Doppler shift compensation

## Project Status

In development — December 2026.

This is an independent electrical engineering project exploring the intersection of RF communications, digital signal processing, embedded systems, and artificial intelligence.
