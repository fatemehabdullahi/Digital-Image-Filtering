# Digital Image Filtering in VHDL

This repository contains a **collaborative academic project** implementing a **hardware-based digital image filtering system** using **VHDL**.  
The design applies a **3×3 spatial convolution filter** to a grayscale image and supports both **smoothing** and **sharpening** operations.

---

## 📌 Project Overview

The system processes a grayscale image stored in memory and applies a 3×3 kernel to each pixel (excluding image borders).  
The implementation is fully synchronous and controlled by a **finite state machine (FSM)**.

Key characteristics:
- Image size: **180 × 160**
- Pixel format: **8-bit grayscale**
- Hardware-oriented, synthesizable VHDL design
- Fully verified using a **file-based testbench**

---

## ✨ Features

- Two filtering modes:
  - **Smooth (Low-pass filter)**
  - **Sharpen (High-pass filter)**
- Synchronous **RAM (64K × 8)** for image storage
- Kernel coefficients stored in **ROM**
- FSM-controlled memory access and computation
- Output image written to a separate memory region
- Testbench supports:
  - File-based RAM initialization
  - Automatic processing start
  - Output image extraction to a text file

---

## 🧠 Architecture Summary

- Input image is stored linearly in RAM
- For each valid pixel position, a 3×3 neighborhood is read
- Kernel coefficients are fetched from ROM based on the selected mode
- Pixel–coefficient products are accumulated using a wide signed accumulator
- Results are normalized, clamped to 8-bit range, and written back to RAM
- Processing completion is indicated via an `Ack` signal

---

## 🧪 Testbench

The testbench performs the following steps:
1. Initializes RAM using an input text file (`input_pixels.txt`)
2. Starts filtering with a single clock pulse
3. Waits for the `Ack` signal
4. Reads the filtered image from RAM
5. Writes the output pixels to `output_pixels.txt`

A dedicated test read interface allows safe inspection of internal RAM contents during simulation.

---

## 🤝 Collaboration

This project was developed **collaboratively** with:

**Ghazaal**  
GitHub repository:  
https://github.com/GhazaalPer/Digital-Image-Filtering-vhdl

Both contributors worked jointly on the system design, VHDL implementation, and simulation.  
Each collaborator maintains a copy of the project on their own GitHub account.

---

## 🛠 Tools & Environment

- VHDL (IEEE `std_logic_1164`, `numeric_std`)
- ModelSim / QuestaSim for simulation
- File-based I/O using `textio`

---

## 📄 License

This project is intended for **educational and academic purposes**.
