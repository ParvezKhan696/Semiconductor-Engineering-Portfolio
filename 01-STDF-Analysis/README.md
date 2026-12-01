# STDF Analysis Dashboard

## Engineering objective
Turn semiconductor test datalogs into device-level and test-level summaries for yield investigation and parametric analysis.

## Application capabilities
- Native STDF ingestion and concurrent multi-file parsing.
- PTR, MPR and FTR measurement processing, device and bin records.
- Yield summary, device summary, hard/soft bin distributions and combined bin matrix.
- Test statistics, Cpk/Cpl/Cpu, filtering, exclusions and CSV export.

## Architecture
```mermaid
flowchart LR
 A[STDF files] --> B[Record parser]
 B --> C[Device aggregation]
 C --> D[Yield and bin analysis]
 C --> E[Test statistics]
 D --> F[Streamlit dashboard]
 E --> F
 F --> G[CSV reports]
```

## Engineering example
For a synthetic population of 100 devices with 96 passing, device yield is 96%. For a stable parametric distribution with mean 0.65 V, standard deviation 0.05 V and limits 0.40–0.90 V, Cpk = min((0.90−0.65)/(3×0.05), (0.65−0.40)/(3×0.05)) = 1.67.

These numbers illustrate the calculations, not measured production results. Capability interpretation requires appropriate distribution and process assumptions.

## Design considerations
Device identity, retest ordering, missing pass/fail flags, bin mapping and consistent units must be validated before comparing lots. The application source and production datasets are not distributed here.

[Back to portfolio](../README.md)
