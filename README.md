# Slyva Crescent Hotel Booking Analysis (2015–2017)

## Executive Summary
This project analyzes the operational performance and financial health of Slyva Crescent Hotel and its companion City Hotel asset. Engineered to transform a massive two-year booking dataset into a clear revenue strategy, this analysis bridges the gap between surface-level occupancy numbers and true financial yield.

By diving deep into booking patterns, guest segments, and distribution channels, the framework uncovers where the business is performing well and pinpoints where it is actively losing money. Ultimately, these insights provide the hotel's leadership team with data-backed strategies to maximize revenue per available room (RevPAR), optimize pricing tiers, and plug a severe cancellation drain.

## Business Problem
The hotel management team is facing a critical revenue threat: a massive baseline cancellation rate of 37%. Because more than one-third of all booked rooms never result in a check-in, the hotel is constantly dealing with unstable inventory planning, skewed staffing forecasts, and lost revenue from empty rooms that could have been sold to paying guests. Additionally, management lacked clarity on which guest segments and booking channels actually generate the highest margins versus which ones demand heavy discounts.

## Objectives
- Identify the root operational and geographic causes behind the 37% cancellation rate.
- Isolate high-yield guest segments to help the marketing team target premium-rate travelers.
- Evaluate the revenue performance of different booking channels to optimize distributor relationships.
- Deliver actionable, low-risk operational recommendations to protect peak summer revenue.

## Dataset & Repository Structure
- **Volume:** 119,390 historical booking observations spanning from July 1, 2015, to August 31, 2017.
- **Key Fields:** `Average Daily Rate (ADR)`, `Lead Time`, `Arrival Month`, `Customer Type`, `Booking Distribution Channel`, and `Country of Origin`.
- **Data Limitations:** The original dataset contained 129,425 missing records across foundational columns like Agent, Company, and Country, along with extreme manual entry errors in the financial fields that required extensive cleaning before analysis could begin.

The specific files within this repository are structured as follows:
* 📊 [Final_Analysis_Workbook.xlsx](./data/hotel_bookings_CLEANED.xlsx) — The final production workbook containing the Power Query ETL pipeline, outlier scrubbing, and analytical Pivot Tables.
* 📄 [Hotel_bookings_raw.csv](./data/hotel_bookings_RAW.csv) — The original, unaltered dataset containing historical hotel booking data.
* 📝 [Data_dictionary.csv](./data/hotel_bookings_DICTIONARY.csv) — A comprehensive metadata reference mapping out the definitions and business context for every data field.

## Tech Stack
- Power Query: For advanced data cleaning, handling null values, removing outliers, and feature engineering.
- Excel / Pivot Tables: For data modeling, demographic segmentation, and aggregating financial metrics.
- Excel Dashboards: For building interactive, stakeholder-ready data visualizations.

## Approach
- **Data Cleaning and Validation:** 
Handled missing fields via strategic imputation. Safely isolated the 112,593 missing Company records with placeholders to keep the operational data intact. Also found and removed a $5,400 manual data entry error in the ADR column that would have completely skewed the hotel's average revenue metrics.

- **Feature Engineering:** 
Created new calculated columns to uncover deeper trends, including total_nights (combining week and weekend stays), total_kids (combining children and babies), and total_revenue (multiplying the actual ADR by the length of stay).

- **Exploratory Analysis & KPI Definition:**
Aggregated baseline performance metrics, establishing a true baseline Average Daily Rate (ADR) of $101.79 and an average stay length of 3.43 nights.

- **Diagnostic Risk Modeling:**
Isolated cancellations across months, lead times, and countries to find out exactly where the revenue leak was concentrated.

- **Insight & Dashboard Generation:**
Transformed the final clean tables into a visual layout to help stakeholders quickly grasp the trade-offs between different booking segments.

## Dashboard Preview
![Dashboard Preview](DASHBOARD.png).

## Key Insights
1. **The Core Revenue Leak**  
The hotel's 37.04% cancellation rate is not evenly distributed. The data reveals an exponential relationship between booking lead time and cancellation probability — the further out a guest books, the less likely they are to show up. August experiences the highest absolute volume of these cancellations, hitting right during peak summer demand.

2. **Geographic Risk Concentration**  
Portugal is the foundational feeder market for the hotel, bringing in 48,589 travelers. However, it also represents the highest structural risk to the business, accounting for 27,518 lost bookings. This single market dwarfs the cancellation numbers of every other country combined.

3. **Customer Segment Yields**  
Independent transient travelers are the most lucrative market segment, commanding a premium rate of $106.95 ADR. On the flip side, corporate Group bookings yield the lowest average rate at $83.49 ADR.

4. **Distribution and Loyalty Trends**  
Travel Agents and Online Travel Agencies (TA/TO) serve as the primary volume engine for the hotel's net top-line revenue. Meanwhile, repeat guests account for a tiny 3.19% of total bookings. Interestingly, the Resort Hotel asset achieves a significantly higher internal loyalty percentage than the larger City Hotel, indicating it has superior customer retention mechanics in place.

## Business Recommendations
- **Introduce Target Cancellation Policies:** Implement strict, non-refundable deposit frameworks for high-risk reservations, specifically targeting bookings originating from Portugal and any bookings made with a lead time exceeding 90 days.

- **Establish Peak Season Overbooking Thresholds:** Use historical cancellation percentages to set strategic overbooking limits for the month of August. This protects the hotel's net revenue from inevitable peak summer cancellation spikes.

- **Replicate the Resort Loyalty Model:** Run an internal audit on the Resort Hotel’s guest experience to understand why it retains customers at a higher percentage. Replicate those specific customer service frameworks at the City Hotel to grow the low 3.19% repeat-guest baseline.
---------------

<div align="center">

💼 Let's connect!

📬 [E-mail](mailto:ifeagwabasil@gmail.com) · [LinkedIn](https://www.linkedin.com/in/Basil-Michael-Ifeagwa) · [X](https://x.com/BasilMichael_)

</div>
