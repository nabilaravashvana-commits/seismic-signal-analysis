# Seismic Signal Analysis Using FFT, STFT, and DWT
*An Academic Digital Signal Processing Project | Data Science – Universitas Negeri Surabaya*

## Overview
This project compares three digital signal processing methods — Fast Fourier Transform (FFT), Short-Time Fourier Transform (STFT), and Discrete Wavelet Transform (DWT) — to identify potential anomalies in seismic signals associated with the Anak Krakatau collapse event on December 22, 2018.

The analysis focuses on seismic signal characteristics in both the time and frequency domains through signal preprocessing, feature extraction, and energy-based comparison.

## Project Objectives
- Analyze seismic signal characteristics across six channels.
- Perform signal preprocessing and data quality validation.
- Identify potential anomaly candidates through signal segmentation.
- Extract features using FFT, STFT, and DWT.
- Compare energy-based characteristics across the three methods.
- Evaluate potential anomalies in the temporal context of the seismic event.

## Dataset
The project analyzes seismic data recorded on December 22, 2018, using six channels from two seismic stations:
- **TNGI:** BHE, BHN, and BHZ.
- **YOGI:** BHE, BHN, and BHZ.
- **Sampling frequency:** 50 Hz.

## Tools & Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- PyWavelets
- Jupyter Notebook

## Methodology
1. **Data Preparation** — Importing libraries and loading seismic data.
2. **Data Validation** — Examining timestamps, signal quality, and flatline conditions.
3. **Signal Preprocessing** — Preparing continuous signal segments for analysis.
4. **Windowing and Candidate Selection** — Applying 300-second windows and identifying potential anomaly candidates.
5. **FFT Feature Extraction** — Analyzing frequency-domain characteristics.
6. **STFT Feature Extraction** — Analyzing time-frequency characteristics.
7. **DWT Feature Extraction** — Applying multiresolution wavelet decomposition.
8. **Statistical Analysis** — Extracting time-domain and frequency-domain features.
9. **Method Comparison** — Comparing energy-based indicators across the three methods.
10. **Temporal Evaluation** — Evaluating potential anomalies in the context of the seismic event.

## Signal Processing Methods
### 1. Fast Fourier Transform (FFT)
FFT is used to analyze the frequency spectrum and extract spectral energy characteristics of seismic signals.

### 2. Short-Time Fourier Transform (STFT)
STFT is used to examine changes in signal frequency characteristics over time through time-frequency analysis.

### 3. Discrete Wavelet Transform (DWT)
DWT is used to analyze signal characteristics at multiple resolution levels using the Daubechies 4 (db4) wavelet.

## Key Results
The analysis compares median energy ratios across two segmentation schemes.
| Method | 300-60-300 s | 60-60-60 s |
|---|---:|---:|
| FFT | 4.6539 | 6.2249 |
| STFT | 3.2486 | 2.2251 |
| DWT | 4.5463 | 2.2373 |

### Key Findings
- FFT produced the highest median energy ratio under both segmentation schemes.
- STFT provided time-frequency information about seismic signal characteristics.
- DWT enabled multiresolution analysis of signal energy.
- The three methods provided complementary perspectives on potential seismic anomalies.

## Visualizations
The notebook includes visualizations of:
- Raw seismic signals.
- Signal preprocessing.
- FFT frequency spectra.
- STFT spectrograms.
- DWT decomposition.
- Comparative method evaluation.

## Conclusion
This project provided practical experience in digital signal processing, seismic data preprocessing, feature extraction, time-frequency analysis, and comparative evaluation of signal processing methods.

The findings highlight the importance of combining multiple analytical approaches to investigate potential anomalies in complex seismic signals.

## Limitations
- The findings depend on the selected seismic dataset and preprocessing parameters.
- Energy-based anomaly indicators do not independently establish the physical cause of an event.
- The results should be interpreted within the context of the available data and temporal evaluation.

## Academic Context
Developed as part of a Digital Signal Processing course in the Data Science undergraduate program at Universitas Negeri Surabaya (UNESA).

**Author:** Nabila Rava Ailshavana
