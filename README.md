# Delivery Service Analysis System

## Project Overview
The Delivery Service Analysis System is a Python-based data analysis project that analyses simulated delivery records to understand delivery performance, identify delays, clean data, and recommend improvements.

## Objectives
- Analyse delivery records.
- Track individual parcel journeys.
- Identify unusual delivery delays.
- Clean and prepare delivery data.
- Evaluate estimated vs actual delivery times.
- Compare delivery performance across areas and methods.
- Recommend improvements to delivery operations.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Delivery-Service-Analysis/
├── datasets/
│   ├── delivery_data.csv
│   └── cleaned_delivery_data.csv
├── notebooks/
│   └── Delivery_Service_Analysis.ipynb
├── src/
├── visualizations/
├── documentation/
├── video/
└── README.md
```

## Dataset Information
The project uses 100 simulated delivery records.

The dataset includes:
- Delivery ID
- Delivery area
- Delivery method
- Pickup date and time
- Delivery distance
- Estimated arrival
- Actual arrival
- Delivery status

## Key Findings
- Total simulated delivery records: 100.
- Completed deliveries: 75.
- Late deliveries: 63 (84% of completed deliveries).
- Early deliveries: 11.
- On-time deliveries: 1.
- Average delay in Peddapuram: 8.19 minutes.
- Average delay in Surampalem: 7.03 minutes.
- Distance-delay correlation: 0.071.

## Visualizations
The project includes charts showing:
1. Delivery performance distribution.
2. Average delivery delay by area.
3. Relationship between delivery distance and delay.

## How to Run the Project

1. Install Python.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

3. Open the project folder in a terminal.
4. Navigate to the notebooks folder:

```bash
cd notebooks
```

5. Start Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Delivery_Service_Analysis.ipynb` and run all cells.

## Conclusion
This project demonstrates how Python data analysis libraries can be used to understand delivery performance and identify possible improvements.

**Note:** All delivery records used in this project are simulated and do not represent actual customer or operational data.