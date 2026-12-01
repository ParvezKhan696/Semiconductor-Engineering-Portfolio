# JTAG Protocol Decoder

## Engineering objective
Transform captured JTAG signals into readable debug-port transactions and assist with offline memory-access sequence analysis.

## Application capabilities
- Streaming waveform CSV and ZIP-based ILA input.
- Rising-edge extraction, TAP synchronization and IR/DR segmentation.
- DPACC/APACC request decoding and response-pipeline tracking.
- ACK/WAIT handling and posted AP read modelling.
- CSW, TAR and SELECT tracking, address increment modelling.
- Memory image reconstruction and Intel HEX export.

## Architecture
```mermaid
flowchart LR
 A[Digital capture] --> B[TCK edge extraction]
 B --> C[TAP state reconstruction]
 C --> D[IR / DR scans]
 D --> E[Request and response decoding]
 E --> F[Register state tracking]
 F --> G[Transaction and memory reports]
```

## Request field format
![35-bit request layout](../assets/jtag-packet.svg)

For an illustrative 35-bit outgoing request, bit 0 is R/W, bits 2:1 encode A[3:2], and bits 34:3 contain the data field. For example, an APACC DRW request with R/W=1 and address field 11 requests a read. An outgoing request alone does not establish successful completion; response alignment and ACK interpretation are essential.

## Design considerations
Incomplete captures, TAP synchronization, scan-chain offsets, unknown levels and posted-read behavior can affect interpretation. Verify reconstructed transactions against known reference captures. No actual memory dumps or capture files are distributed here.

[Back to portfolio](../README.md)
