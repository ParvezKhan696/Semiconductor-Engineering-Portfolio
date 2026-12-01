# RF IQ Analyzer

## Engineering objective
Analyze captured complex I/Q signals and swept-frequency receiver measurements to investigate gain, bandwidth and spectral behavior.

## Application capabilities
- Capture grouping and frequency extraction.
- Complex signal and FFT analysis.
- Tone amplitude and gain calculations.
- Interpolated −3 dB bandwidth and passband ripple.
- Frequency-response plots, spectrum overlays and CSV reports.

## Architecture
```mermaid
flowchart LR
 A[I and Q captures] --> B[Complex samples]
 B --> C[Windowed spectral analysis]
 C --> D[Tone amplitude]
 D --> E[Calibrated gain]
 E --> F[Bandwidth and ripple]
 F --> G[Plots and reports]
```

## Illustrative frequency response
![Synthetic response](../assets/rf-response.svg)

Illustration only: a normalized response with −3 dB crossings at −2 MHz and +2 MHz gives a 4 MHz bandwidth. This is not a production measurement.

## Measurement considerations
FFT amplitude scaling, coherent gain, non-coherent sampling, ADC full-scale, input reference and impedance conventions must be consistent. dBFS, dBm and gain are different quantities.

[Back to portfolio](../README.md)
