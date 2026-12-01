# Solar Energy Business & Financial Analysis

## Project overview
A beginner Excel model to explore how solar system capacity, estimated energy generation, electricity tariff, project cost and operating cost affect indicative annual savings and simple payback.

## Tools
- Microsoft Excel
- CSV input file

## Files
- `Solar_Business_Analysis.xlsx` — editable assumptions, calculated metrics, capacity scenarios and a chart.
- `solar_scenario_inputs.csv` — model input assumptions.

## Business questions
1. How much electricity might a solar system generate under the chosen yield assumption?
2. What is the indicative annual electricity bill saving under the chosen tariff and self-consumption assumptions?
3. How do system capacity and project cost affect simple payback?
4. How do 5 kW, 10 kW, 20 kW and 50 kW scenarios compare?

## Calculations
- Daily Generation = Capacity × Daily Yield per kW
- Annual Generation = Daily Generation × Days per Year
- Annual Savings = Annual Generation × Tariff × Self-consumption Share
- Annual O&M = Installed Cost × O&M Rate
- Annual Net Benefit = Annual Savings − Annual O&M
- Simple Payback = Installed Cost ÷ Annual Net Benefit

## Important assumptions and limitations
All default numbers are **illustrative learning assumptions**, not market quotations or guaranteed performance. Actual generation depends on site location, solar irradiation, orientation, shading, weather, equipment, degradation and system losses. Actual bill savings depend on tariff rules, export arrangements, fixed and demand charges, taxes, and the share of solar generation consumed on-site. Project cost and O&M should be replaced with current, verified project-specific values.

This workbook is not an engineering design, financial offer, subsidy assessment, or investment recommendation.

## Status
Starter model created for learning. Review and understand each assumption and formula before presenting it as a completed portfolio project.
