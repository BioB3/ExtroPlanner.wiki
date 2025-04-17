# Objectives
The objective of this test plan, is to verify that the historical weather API endpoints provide correct data with error handling as well as verify that related frontend components display correct data.

## Features to be tested
### API Overview
- ```/weather```: Return the latest weather data for the given location. If a datetime is specified returns the closest weather data for the given location.
- ```/weather/last```: Return the weather data from the previous x days.

- ```/weather/aggregate```: Return the average weather conditions from the previous x days.

- ```/{weather condition}/max```: Return the max recorded weather condition from the previous x days.

- ```/{weather condition}/min```: Return the min recorded weather condition from the previous x days.

### Frontend components
- Line charts and bar charts for weather statistics
- Frontend API calls

## Scope of testing
- APIs: Returned data's structure + validity, and API error handling
- Frontend API calls: Ability to call backend components and get data.
- Frontend visualizations: Correctness of displayed charts.

## Testing levels and testing types
### Testing levels
- Unit testing
- Integration testing
- Acceptance testing
### Testing types
- Unit tests
- End to end tests

## Entry criteria
- The Test cases and documentation have been created.
- A working version of the software is available.
- The database has sufficient data for testing

## Exit criteria
- The testing is concluded and there are no functional bugs
- All major bugs reported by the test cases are fixed in a bugfix branch

## Test Scenario: View past weather statistics
## Web UI
### Test Cases:

## API
### Test Cases:

## Test plan Report

[Link to test report](https://docs.google.com/document/d/1R1f1p7bK2W9ob9m_zBvFNJ4xGYl_A7ocnLWS30o-0SI/edit?usp=sharing)