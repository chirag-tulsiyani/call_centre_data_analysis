# Call Centre Analysis

## Project Overview

This project focuses on analysing call centre operations and customer interactions using Microsoft Power BI.

The dashboard provides insights into call volumes, call duration, customer sentiment, response time and call centre performance. It helps users explore the data through interactive charts, KPI cards and filters.

## Project Objectives

- Analyse the overall volume of customer calls.
- Understand total and average call handling duration.
- Monitor call response performance.
- Identify common reasons for customer interactions.
- Analyse customer sentiment across different calls.
- Compare call volumes across states and call centre locations.
- Understand the distribution of calls across communication channels.

## Tools Used

- Microsoft Power BI Desktop

## Dataset Description

The dataset contains 32,941 customer call records with 12 columns.

Call Details: Unique Call ID, Call Timestamp, and Call Duration.
Location Details: Call Centre City, Customer City, and State.
Customer Information: Customer Name and Communication Channel.
Call Analysis: Reason for Contact, Response Time, and Sentiment.
Customer Satisfaction: CSAT Score to measure customer satisfaction.

## Dashboard – HOME

The HOME dashboard provides an overview of call centre performance through KPI cards, charts and interactive filters.

### Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

1. **Total Calls:** Total number of customer calls received.
2. **Total Call Duration (Hours):** Total time spent handling calls in hours.
3. **Total Call Duration (Minutes):** Total time spent handling calls in minutes.
4. **Average Call Duration (Minutes):** Average time spent handling each call.
5. **Response Time Percentage:** Percentage of calls belonging to the selected response time categories.

### Visualisations

| Visualisation | Purpose |
|---|---|
| Total Calls by Day | Shows daily call volumes. |
| Total Calls by State | Displays the geographical distribution of calls. |
| Total Calls by Reason | Identifies the most common reasons for customer interactions. |
| Total Calls by Channel | Shows the distribution of calls across communication channels. |
| Total Calls by Sentiment | Analyses customer sentiment. |
| Total Calls by Call Centre | Compares call volumes across different call centre locations. |

### Interactive Filters

The dashboard includes the following slicers:

- Date
- Channel
- City

These filters allow users to explore the dashboard based on their selected criteria.

## Data Preparation and Analysis

The project involves the following Power BI concepts and techniques:

- Data cleaning and transformation using Power Query.
- Creation of a separate Date Table using DAX.
- Establishment of relationships between the Date Table and the main dataset.
- Creation of calculated columns for day names and day numbers.
- Sorting weekdays in chronological order.
- Creation of DAX measures for KPI calculations.
- Development and formatting of interactive charts and visualisations.

## DAX Measures

The following measures were created for the dashboard:

- Total Calls
- Total Call Duration (Minutes)
- Total Call Duration (Hours)
- Average Call Duration (Minutes)
- Response Time Percentage
