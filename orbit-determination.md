# Orbit Determination

## Overview

Orbit determination (OD) computes the spacecraft's position and velocity from tracking measurements. Results are used for contact scheduling, instrument pointing, and collision avoidance.

## Tracking Data Types

- **Range**: Two-way light time measurement (accuracy: ±1m)
- **Doppler**: Frequency shift of carrier signal (accuracy: ±0.1 mm/s)
- **Angles**: Antenna azimuth/elevation (accuracy: ±0.01°)
- **GPS**: Onboard receiver navigation solution (when available)

## State Vector

The spacecraft state is defined by 6 elements at a reference epoch:
- Position: X, Y, Z in Earth-Centered Inertial (ECI) frame [km]
- Velocity: VX, VY, VZ in ECI frame [km/s]

## Processing Pipeline

1. Collect tracking data from ground stations
2. Apply calibrations (tropospheric delay, ionospheric correction, station clock offset)
3. Run batch least-squares estimator (weighted)
4. Propagate orbit forward using force model:
   - Earth gravity: 70x70 spherical harmonics (EGM2008)
   - Third body: Sun, Moon (DE440 ephemeris)
   - Solar radiation pressure: cannonball model with estimated Cr
   - Atmospheric drag: NRLMSISE-00 model with estimated Cd
5. Generate predicted ephemeris for next 7 days
6. Distribute to mission planning and ground station scheduling

## Accuracy Requirements

| Orbit Type | Position (3σ) | Velocity (3σ) |
|-----------|---------------|----------------|
| LEO (500km) | < 25m | < 0.03 m/s |
| MEO (20,000km) | < 100m | < 0.01 m/s |
| GEO (36,000km) | < 500m | < 0.05 m/s |

## Conjunction Assessment

- Screen predicted ephemeris against TLE catalog (Space-Track)
- Flag any object approaching within 5km
- If probability of collision > 1e-4, initiate avoidance maneuver planning
- Coordinate with 18th Space Defense Squadron for high-interest events
