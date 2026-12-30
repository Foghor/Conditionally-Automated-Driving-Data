Conditionally Automated Driving Takeover Data
==============================================

## Overview

This repository hosts data from a driving simulator study investigating takeover time (TOT) in SAE Level 3 conditionally automated driving. Participants experienced takeover requests across four driving scenarios, each with two complexity levels, while engaged in non-driving related tasks.

The dataset supports research on different aspects of takeover studies depending on intended goals.

## Dataset contents

The data files are located in the `data/` directory. Each file is described by a companion `.data` metadata file.

## Data columns

Data columns include:


| Column  | Variable                                      | Range                                              |
|---------|-----------------------------------------------|----------------------------------------------------|
| Data:0  | SIMULINK's time                               | 0 : 0.01 : ∞                                      |
| Data:1  | SCANeR's time                                 | 0 : 0.01 : ∞ [s]                                  |
| Data:2  | TOR occurrence                                | 0: Not occurred; 1 or 2: Occurred                  |
| Data:3  | Driving mode                                  | 0: Manual; 2: Autonomous                           |
| Data:4  | Steering wheel angle                          | [rad] Left: positive; middle: 0; Right: negative   |
| Data:5  | Time to collision                             | [s] 999 in infinity                                |
| Data:6  | Type of NDRT                                  | 1: Reading; 2: Proofreading; 3: Proofreading aloud |
| Data:7  | Set when driver repeats the correct word      | 0: Default; 1: Repeat aloud (intended but not used)            |
| Data:8  | Acceleration                                  | [m/s²]                                             |
| Data:9  | Position(x) of car from opposite/bicycle      | [m]                                                |
| Data:10 | Position(y) of car from opposite/bicycle      | [m]                                                |
| Data:11 | Speed of car from opposite/bicycle            | [km/h]                                             |
| Data:12 | Indicators                                    | −1: Right; 0: Off; 1: Left                         |
| Data:13 | Type of TOR                                   | 1: Simple; 2: Right/Left                           |
| Data:14 | Number of scenario                            | 5 scenarios × 3 levels                             |
| Data:15 | Speed limit                                   | [km/h]                                             |
| Data:16 | Accelerator pedal                             | [0,1] 0: Released; 1: Pressed                      |
| Data:17 | Speed                                         | [km/h]                                             |
| Data:18 | Departure from centre of specified lane       | [m]                                                |
| Data:19 | Brake pedal                                   | [0,…) 0: Released                                  |
| Data:20 | Position(x) of Pedestrian/TOR car ahead       | [m]                                                |
| Data:21 | Position(y) of Pedestrian/TOR car ahead       | [m]                                                |
| Data:22 | Speed of Pedestrian/TOR car ahead             | [km/h]                                             |


## Citation

If you use this dataset, please cite:

> [Foghor Tanshi and Dirk Söffker]. (2026). Conditionally Automated Driving Takeover Data. GitHub. https://github.com/Foghor/Conditionally-Automated-Driving-Data

## Licence

This dataset is published under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence.

You are free to adapt the data for any purpose, provided you give appropriate credit.
Please link to this repository rather than modifying or redistributing the data directly to others,
so that users always access the most current version.

## Contact

For access to and questions about this dataset, please open an [issue](https://github.com/Foghor/Conditionally-Automated-Driving-Data/issues).
