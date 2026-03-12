# Proof-of-Workout (PoWk) Protocol

The Proof-of-Workout (PoWk) protocol is the core consensus mechanism of the FastFitHub ecosystem. It ensures that physical activity data is verified, scored, and rewarded in a decentralized and transparent manner.

## Core Principles

The PoWk protocol is built on three main pillars:

1.  **Verification**: Ensuring that the physical activity data submitted by users is authentic and meets the minimum requirements for duration, intensity, and movement.
2.  **Scoring**: Quantifying the effort and intensity of the workout through a deterministic activity score.
3.  **Anchoring**: Recording the proof of the workout on a public blockchain (Solana) to provide an immutable audit trail.

## Verification Rules

A workout is considered verified if it meets the following criteria:

- **Duration**: Minimum of 20 minutes of continuous activity.
- **Heart Rate**: Average heart rate must be at least 110 bpm.
- **Movement**: Continuous physical movement must be detected throughout the session.

## Anti-Cheat Mechanisms

To maintain the integrity of the protocol, several anti-cheat checks are performed:

- **Unrealistic Speed**: Activities with speeds exceeding 35 km/h are flagged and rejected.
- **Heart Rate Consistency**: Heart rate data is analyzed for patterns that suggest artificial manipulation.
- **Device Fingerprinting**: Ensuring that data originates from trusted wearable devices.
