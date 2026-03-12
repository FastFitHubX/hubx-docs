# Verification Model

The Verification Model is the mathematical framework used to validate physical activity data and generate a Proof-of-Workout (PoWk) certificate.

## Data Inputs

The model takes the following inputs from wearable devices:

- **Duration**: Total time of the workout in minutes.
- **Heart Rate**: Average heart rate in beats per minute (bpm).
- **Distance**: Total distance covered in kilometers (km).
- **Movement Flag**: Boolean indicating if movement was detected.

## Verification Logic

The model applies a series of rules to determine if a workout is valid:

1.  **Minimum Requirements**: `duration >= 20 AND heart_rate >= 110 AND movement_flag == true`.
2.  **Anti-Cheat Analysis**: `distance / (duration / 60) <= 35`.
3.  **Data Integrity**: Ensuring that the data is consistent and has not been tampered with.

## Proof Generation

Once a workout is verified, the model generates a deterministic SHA256 hash of the workout data. This hash is then anchored to the Solana blockchain, providing a permanent and verifiable record of the activity.
