# Mantra Acoustic Analysis

## Overview
This project investigates the acoustic properties of a human speech signal—specifically, a recording of the Mahā Mṛtyuñjaya Mantra. The goal is to bridge the gap between digital signal processing (DSP) and human semantics by exploring what a computer can mathematically extract from a sound wave, and reflecting on what elements of human expression remain beyond the scope of digital analysis.

## Core Concepts Explored
This notebook breaks down the audio signal into three distinct mathematical visualizations:
* **The Waveform (Time Domain):** Visualizing amplitude (loudness) variations over time.
* **Fast Fourier Transform - FFT (Frequency Domain):** Deconstructing the complex sound wave into its fundamental frequency spikes and harmonics at a single point in time.
* **The Spectrogram:** Combining time, frequency, and amplitude to map the dynamic resonance and vowel formants (F1, F2, F3) across the duration of the chant.

## Tech Stack
This project was built from scratch in Python using standard data science and audio processing libraries:
* `Python 3.x`
* `librosa` (for audio loading and spectrogram generation)
* `scipy.fft` (for Fast Fourier Transform calculations)
* `numpy` (for array manipulation and mathematical operations)
* `matplotlib` (for plotting and data visualization)

## Setup and Installation
To run the Jupyter Notebook locally, ensure you have the required libraries installed.

1. Clone or download this repository.
2. Ensure the audio file (`maha-mrityunjaya-mantra.wav`) is in the same root directory as the `.ipynb` file.
3. Install the dependencies using pip:
   ```bash
   pip install numpy matplotlib scipy librosa