# AI-Project-CTU-

## Data format

The file containing all recorded data is `full_data.mat`. Each row of the matrix
contains data for one subject, annotated with the following fields:

- Accelerometer data
- Gender
- Age
- Height
- Weight

## Recorded activities

Each subject's accelerometer data contains records for the following activities:

- `StandingUpFS`
- `StandingUpFL`
- `Walking`
- `Running`
- `GoingUpS`
- `Jumping`
- `GoingDownS`
- `LyingDownFS`
- `SittingDown`
- `FallingForw`
- `FallingRight`
- `FallingBack`
- `HittingObstacle`
- `FallingWithPS`
- `FallingBackSC`
- `Syncope`
- `FallingLeft`

## Trials and smartphone placement

Each activity has between two and six trials per subject:

- For activities with two trials, the first was recorded with the smartphone in
    the right pocket and the second in the left pocket.
- For activities with six trials, the first three were recorded with the
    smartphone in the right pocket and the remaining three in the left pocket.

## Activity record format

Each activity record consists of six rows:

1. The first three rows contain acceleration data along the x-, y-, and
     z-directions.
2. The fourth and fifth rows contain the time instants.
3. The sixth row contains the magnitude of the raw signal.