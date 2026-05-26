# Logistics Routing Assignment

## Overview

This project simulates package delivery routing using warehouses and delivery agents.

The program:

- Reads input data from `base_case.json`
- Assigns each package to the nearest available agent
- Calculates travel distances
- Tracks agent performance
- Generates output reports in JSON and CSV formats

---

## Files Included

- `Logistics_Assignment.ipynb` - Jupyter Notebook containing the solution
- `base_case.json` - Input data
- `report.json` - Generated delivery report
- `report_final.csv` - Generated CSV report
- `README.md` - Project documentation

---

## Technologies Used

- Python 3
- Jupyter Notebook

Libraries Used:
- json
- math
- csv

No external packages are required.

---

## Approach

1. Load warehouse, agent, and package data from the input JSON file.
2. For each package:
   - Identify the source warehouse.
   - Find the nearest agent to that warehouse.
   - Assign the package to that agent.
   - Calculate:
     - Agent → Warehouse distance
     - Warehouse → Destination distance
   - Update the agent's location to the destination.
3. Track:
   - Packages delivered per agent
   - Total distance travelled per agent
4. Calculate efficiency for each agent.
5. Determine the best-performing agent.
6. Export results to JSON and CSV formats.

---

## Assumptions

### 1. Package Processing Order
Packages are processed in the same order as they appear in the input JSON file.

### 2. Agent Assignment
The nearest available agent to the warehouse is selected for package pickup.

### 3. Tie-Breaking Rule
If multiple agents are at the same minimum distance from a warehouse, the first agent encountered during iteration is selected.

### 4. Agent Movement
After completing a delivery, the agent's current location is updated to the delivery destination.

### 5. Distance Calculation
Euclidean distance is used for all travel calculations:

distance = √((x₂ - x₁)² + (y₂ - y₁)²)

### 6. Efficiency Calculation
Efficiency is calculated as:

Efficiency = Total Distance Travelled / Packages Delivered

A lower efficiency value indicates better performance.

### 7. Agents With No Deliveries
Agents who are not assigned any packages are given an efficiency value of 0.

### 8. Operational Constraints
The simulation assumes:
- No traffic delays
- No delivery time windows
- No vehicle capacity limits
- Unlimited warehouse inventory

---

## Output Files

### report.json

Contains:
- packages_delivered
- total_distance
- efficiency
- best_agent

### report_final.csv

Contains:
- Agent ID
- Packages Delivered
- Total Distance Travelled
- Efficiency

Also includes a summary row showing the overall best agent.

---

## Time Complexity

Let:

- P = Number of packages
- A = Number of agents

For each package, all agents are checked to find the nearest one.

Time Complexity: O(P × A)

Space Complexity: O(A)

---

## Author

Tejas Oke
