# ILA Waveform Viewer

## Engineering objective
Inspect digital captures independently of the Vivado environment and support the transition from captured signals to ATE timing development.

## Application capabilities
- CSV, VCD and ZIP-based native ILA capture parsing.
- Multi-capture archive selection and signal selection.
- Digital waveform and bus visualization, trigger markers and PNG export.
- Desktop GUI and headless command-line operation.
- SmarTest EQNSET and WAVETBL template generation.

## Architecture
```mermaid
flowchart LR
 A[CSV / VCD / ILA] --> B[Capture parser]
 B --> C[Waveform model]
 C --> D[GUI and CLI]
 D --> E[Waveform export]
 C --> F[Timing template generator]
 F --> G[EQNSET and WAVETBL]
```

## Illustrative waveform
![Synthetic logic waveform](../assets/ila-waveform.svg)

The diagram is an illustrative digital capture, not a screenshot or customer measurement.

## Design considerations
Capture time units, sample alignment, unknown logic levels and signal widths require careful interpretation. Generated timing templates must be verified against the target tester configuration before deployment.

[Back to portfolio](../README.md)
