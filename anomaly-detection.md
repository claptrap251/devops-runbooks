# Telemetry Anomaly Detection

## Overview

Automated anomaly detection monitors spacecraft health telemetry in real-time. The system flags deviations from nominal behavior and alerts the operations team.

## Monitored Parameters

### Power System
- Solar array current and voltage
- Battery state of charge (%)
- Bus voltage (nominal: 28V ± 0.5V)
- Power consumption per subsystem

### Thermal
- Component temperatures (60+ sensors)
- Heater on/off cycling
- Radiator performance

### Attitude
- Quaternion (pointing accuracy)
- Reaction wheel speeds and torques
- Star tracker availability
- Gyroscope rates

### Communications
- Signal-to-noise ratio (SNR)
- Bit error rate (BER)
- Transponder lock status
- Data storage fill level

## Detection Methods

### Limit Checking
- Red limits: immediate alert (hardware at risk)
- Yellow limits: warning (trending toward red)
- Per-parameter thresholds, updated seasonally for orbital thermal variations

### Statistical
- Rolling 24-hour mean and standard deviation per parameter
- Alert when value exceeds 3σ from rolling mean
- Accounts for expected orbital variations (eclipse entry/exit)

### Pattern Recognition
- Trained on 2 years of nominal telemetry
- Detects subtle multi-parameter correlations
- Examples: battery degradation trend, reaction wheel bearing wear signature
- Retrained quarterly with latest nominal data

## Alert Routing

| Severity | Response Time | Action |
|----------|--------------|--------|
| **Red** | Immediate | Page on-call engineer, auto-safing may trigger |
| **Yellow** | 30 minutes | Slack notification to ops team |
| **Info** | Next shift | Logged for trend analysis |

## False Positive Handling

- Target false positive rate: < 5%
- Each alert includes confidence score and context
- Operators can mark alerts as "expected" (e.g., planned maneuver)
- Feedback loop: marked false positives improve future detection
