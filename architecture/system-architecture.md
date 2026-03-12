# System Architecture

The FastFitHub ecosystem is a decentralized platform that integrates physical activity data with blockchain technology to reward users for their physical efforts.

## Architecture Overview

The system consists of several key components:

1.  **Wearable Devices**: Collect physical activity data (duration, heart rate, distance, movement).
2.  **PoWk Backend**: Verifies workout data, calculates activity scores, and generates proof hashes.
3.  **Solana Blockchain**: Anchors proof hashes to provide an immutable audit trail.
4.  **HUBX Smart Contracts**: Handle tokenomics, staking, governance, and reward distribution.
5.  **FastFitHub App**: The user interface for submitting workouts and claiming rewards.

## Data Flow

1.  **Workout Submission**: User submits workout data from their wearable device to the PoWk backend.
2.  **Verification**: The PoWk backend validates the data and calculates an activity score.
3.  **Anchoring**: The PoWk backend generates a proof hash and anchors it to the Solana blockchain.
4.  **Reward Distribution**: The PoWk backend triggers the `RewardDistributor` smart contract to allocate rewards to the user.
5.  **Claiming**: The user claims their rewards through the FastFitHub app.
