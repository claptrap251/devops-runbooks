# Telemetry Data Ingestion Pipeline

## Overview

Satellite telemetry arrives as raw binary frames from ground stations worldwide. The ingestion pipeline decodes, validates, and routes frames to downstream processors.

## Ground Station Network

| Station | Location | Band | Antenna |
|---------|----------|------|---------|
| GS-01 | Svalbard, Norway | S/X | 13m dish |
| GS-02 | Wallops, Virginia | S/X | 11m dish |
| GS-03 | Alice Springs, Australia | S/X | 9m dish |
| GS-04 | Santiago, Chile | S | 7m dish |

## Frame Format

Each telemetry frame is 1115 bytes:
- Sync marker: 4 bytes (0x1ACFFC1D)
- Spacecraft ID: 2 bytes
- Timestamp: 8 bytes (TAI epoch, microsecond precision)
- Sequence counter: 4 bytes
- Payload: 1089 bytes (CCSDS packets)
- CRC-32: 4 bytes
- Reed-Solomon parity: 4 bytes

## Processing Steps

1. **Frame Sync**: Locate sync markers in raw bit stream
2. **Error Correction**: Apply Reed-Solomon decoding (can correct up to 2 byte errors)
3. **CRC Validation**: Verify frame integrity, drop corrupted frames
4. **Decommutation**: Extract CCSDS packets from payload
5. **Routing**: Send packets to appropriate processor based on APID
6. **Archival**: Store raw frames in cold storage (S3 Glacier)

## Throughput

- Average: 2,400 frames/minute during contact passes
- Peak: 8,000 frames/minute during high-rate science downlink
- Latency target: < 500ms from ground station receive to packet routing
- Data volume: ~15 GB/day across all spacecraft
