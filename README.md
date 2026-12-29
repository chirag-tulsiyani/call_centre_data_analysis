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
