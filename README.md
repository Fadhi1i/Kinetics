# Chemical Kinetics Reaction Order Analyzer

A specialized Python tool designed to automate the determination of reaction kinetics from experimental time-concentration data. This script processes raw datasets to identify the rate law that best fits the physical behavior of the reaction.

## 📊 Overview
In chemical engineering, determining the reaction order is critical for reactor design and scale-up. This tool automates the "Method of Integration" by transforming raw concentration data into four specific linearized forms:
* **Zero Order:** $[A]$ vs. Time
* **First Order:** $\ln[A]$ vs. Time
* **Second Order:** $1/[A]$ vs. Time
* **Third Order:** $1/[A]^2$ vs. Time

## 🛠️ Technical Stack
* **Data Handling:** `pandas` for reading `.csv` and `.xlsx` sensor logs.
* **Mathematics:** `numpy` for vectorized logarithmic and reciprocal transformations.
* **Statistics:** `scipy.stats.linregress` for calculating $R^2$ values and rate constants ($k$).
* **Visualization:** `matplotlib` for multi-plot comparative diagnostics.

## 📈 Initial Analysis Result
The current diagnostic output showcases the script's ability to handle high-frequency sensor data (10,000+ data points). 

### Statistical Scoreboard:
| Order | R-squared Fit | Verdict |
| :--- | :--- | :--- |
| Zero | 0.5931 | Current "Best" Fit |
| First | 0.5060 | |
| Second | 0.2246 | |
| Third | 0.2243 | |

### Diagnostic Visualization:
![Uncleaned Kinetics Plots](Uncleaned_plot.png)

## 🚀 How to Run
1. Ensure `kinetics_data.csv` or `large_kinetics_data.xlsx` is in the root directory.
2. Install dependencies: 
   ```bash
   pip install pandas numpy matplotlib scipy openpyxl
3. Execute the analyzer:Bashpython plotter.py
The script will generate a 2x2 diagnostic grid and print a final verdict to the terminal including the calculated Rate Constant ($k$) for the winning model.
---

