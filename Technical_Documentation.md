# DELIVERY SERVICE ANALYSIS SYSTEM
### Technical Documentation

## 1. Introduction

The Delivery Service Analysis System is a Python-based data analysis project designed to analyse simulated parcel delivery records. It evaluates delivery performance, identifies delays, cleans records, and provides recommendations for improving delivery operations.

## 2. Problem Statement

Delivery services need to monitor their performance and ensure that parcels reach customers within estimated delivery times.

This project analyses delivery records to identify delays, evaluate estimation accuracy, and understand differences in delivery performance across locations and delivery methods.

## 3. Objectives

- Create and analyse delivery records.
- Track individual parcel journeys.
- Identify unusual delivery delays.
- Clean and prepare delivery data.
- Evaluate estimated and actual delivery times.
- Compare delivery performance across areas and methods.
- Provide recommendations based on analysis.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive development |

## 5. Dataset Description

The project uses 100 simulated delivery records.

The dataset contains:
- Delivery_ID
- Area
- Delivery_Method
- Pickup_Date
- Pickup_Time
- Distance_KM
- First_Estimate_Minutes
- Estimated_Arrival
- Actual_Arrival
- Delivery_Status
- Relevant_Details
- Record_Type

## 6. Implementation

### Task 1: Build Delivery Service
Created a dataset containing 100 simulated delivery records.

### Task 2: Follow a Parcel
Selected a parcel and analysed its pickup time, estimated arrival, actual arrival, and delay.

### Task 3: Identify Anomalies
Analysed completed deliveries and calculated delivery delays. Used the Interquartile Range (IQR) method to identify statistical outliers.

### Task 4: Clean Data
Checked missing values and duplicate records. Converted date columns into datetime format. Preserved missing actual arrival times for unfinished and cancelled deliveries.

### Task 5: Evaluate Delivery Accuracy
Compared estimated and actual delivery durations and classified deliveries as early, on time, or late.

### Task 6: Test Conclusions
Analysed the relationship between delivery distance and delay, compared delivery methods, and examined area-wise performance.

### Task 7: Recommendations
Suggested improvements based on the findings.

## 7. Results and Findings

Out of 100 delivery records:
- Completed: 75
- Unfinished: 15
- Cancelled: 10

Among 75 completed deliveries:
- Late: 63 (84%)
- Early: 11 (14.67%)
- On Time: 1 (1.33%)

### Area-wise Performance

| Area | Average Delay |
|---|---:|
| Peddapuram | 8.19 minutes |
| Surampalem | 7.03 minutes |

### Delivery Method Performance

| Method | Average Delay |
|---|---:|
| Bike | 7.32 minutes |
| Scooter | 7.89 minutes |

### Distance and Delay
The correlation coefficient between delivery distance and delay was 0.071, indicating a very weak positive linear relationship.

## 8. Visualizations

The project includes:
1. Delivery Performance Distribution.
2. Average Delivery Delay by Area.
3. Delivery Distance vs Delay.

## 9. Recommendations

- Improve estimated delivery time calculations.
- Monitor area-wise delivery performance.
- Investigate deliveries with high delays.
- Improve delivery planning.
- Consider pickup time, traffic, and workload.
- Perform regular delivery data analysis.

## 10. Conclusion

The project demonstrates how Python libraries can be used to analyse delivery operations and identify possible performance improvements.

The analysis showed that most completed deliveries were late compared to their estimated arrival times. It also identified differences in average delays between delivery areas and delivery methods.

**Note:** This project uses simulated data. The findings are educational and should not be treated as actual delivery-service performance measurements.