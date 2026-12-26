# Economic and Emission Dispatch Optimization of a Six-Generator Power System

## Project Overview

This project investigates the optimal allocation of electrical power generation among six thermal generators to meet a total demand of 900 MW while minimizing generation costs and environmental emissions.

Three dispatch strategies were investigated using MATLAB:

- Economic Load Dispatch (ELD)
- Economic Emission Dispatch (EED)
- Combined Economic and Emission Dispatch (CEED)

The project explores the trade-off between the economic operation of power plants and the environmental impact of electricity generation.

## Methodology

The project employs the lambda-iteration method to determine generator power allocations under different dispatch objectives.

The three optimization strategies are:

1. **Economic Load Dispatch (ELD):** Determines generator outputs to minimize total fuel cost while satisfying the power demand.
2. **Economic Emission Dispatch (EED):** Determines generator outputs to minimize total pollutant emissions.
3. **Combined Economic and Emission Dispatch (CEED):** Considers both generation cost and emissions through a weighted optimization approach.

The resulting generator allocations are evaluated based on total operating cost and emission levels.

## Results

The following results were obtained for the three dispatch strategies:

| Dispatch Strategy | Total Cost ($/h) | Total Emissions (kg/h) |
|---|---:|---:|
| Economic Load Dispatch (ELD) | 9,579.73 | 16,719.24 |
| Combined Dispatch (CEED, w = 0.5) | 9,605.00 | 14,162.10 |
| Economic Emission Dispatch (EED) | 9,687.10 | 13,044.50 |

### Key Observations

- ELD achieved the lowest generation cost among the three strategies.
- EED resulted in the lowest total emissions.
- CEED provided a compromise between economic cost and environmental performance.
- The results demonstrate the trade-off between economic efficiency and emission reduction in thermal power generation.

## Technologies and Concepts

- MATLAB
- Power System Analysis
- Economic Load Dispatch
- Economic Emission Dispatch
- Combined Economic and Emission Dispatch
- Lambda-Iteration Method
- Constrained Optimization
- Environmental Impact of Power Generation

## Academic Context

- **Course:** EEE 4631 – Power System III
- **Institution:** Islamic University of Technology (IUT)
- **Project Type:** Academic Engineering Project
- **System:** Six-generator thermal power system
- **Power Demand:** 900 MW
- **Implementation Tool:** MATLAB


## My Contributions

- **MATLAB Implementation:** Implemented the lambda-iteration method in MATLAB to determine optimal power generation allocations among the six thermal generators.
- **Dispatch Calculations:** Performed economic load dispatch (ELD) and emission dispatch (EED) calculations to evaluate generator scheduling under different optimization objectives.
- **Optimization Analysis:** Worked on evaluating the trade-off between generation cost and environmental emissions in power system operation.

## Team Project

This was a collaborative academic project completed as part of the EEE 4631 – Power System III course at the Islamic University of Technology (IUT).

## Project Report

The accompanying report contains the system parameters, mathematical formulation, optimization methodology, generator dispatch results, and comparative analysis.

