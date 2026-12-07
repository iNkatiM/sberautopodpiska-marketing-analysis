# SberAutoPodpiska - Marketing & User Conversion Analysis

## Project Overview
This project focuses on the analysis of user behavior, traffic acquisition channels and conversion rates for SberAutoPodpiska; a digital car subscription service.

The project was developed as a capstone project of a Data Analytics program with an emphasis on solving business problems through data-driven decision-making.

Analyzed a large-scale Google Analytics dataset comprising over 1.86 million website sessions, 1.39 million unique clinet IDs and 15.7 million uuser interactions records to evaluate marketing channel perfomance, user behavior and conversion efficency.

## Business Objectives
The primary objective is to identify factors associated with User Conversion and provide actionable recommendations to improve marketing and product perfomance.

The analysis focuses on the following business questions:
* Which traffic acquisition channels generate the Highest Conversion Rate?
* Is there a significant difference in Conversion between Organic and Paid traffic?
* Do Mobile and Desktop users demonstrate different Conversion behavior?
* How does geographical location relate to Conversion Rates?
* Which car brands and models generate the highest user interest?
* How effective are social media channels in attracting and converting users?

## Dataset
The project is based on two Google Analytics datasets:
|Dataset | Description|
|------------|------------|
|GA Sessions | Website sessions, traffic sources, device characteristics, geographical information|
|GA Hits | User interactions, page visits, recorded website events|

The datasets are connected through the session_id identifier, which makes it possible to analyze user interactions at the session level.

## Tools & Technologies
* Python
* Pandas
* NumPy
* SciPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Statistical hypothesis testing

## Analytical Approach

**1. Data Cleaning and Preparation**
* Data quality assessment
* Missing value analysis
* Duplicate detection
* Data type transformation
* Identification of relevant user events
* Feature Engineering
* Inregration of session-level and event-level data

**2. Exploratory Data Analysis**

The exploratory analysis focuses on understanding traffic distribution and user behavior across different segments:
* Traffic acquisition channels
* Advertising sources and campaigns
* Device categories
* Geographical locations
* Car brands and models
* Social media traffic
* Target user actions

**3. Conversion Analysis**

  Conversion Rate (CR) is used as the primary perfomance metric.
  
  **CR = Number of sessions with target action / Total number of sessions * 100%**

  The session-level approach prevents multiple target events within a single session from artifically increasing the Conversion Rate.
  
**4. Statistical Hypothesis Testing**

The analysis evaluates three main hypotheses:
|Hypothesis|Comparison|
|----------|-----------|
|Hypothesis 1|`Organic` vs `Paid` traffic Conversion ![Organic vs. Paid](images/org_paid.png)| 
|Hypothesis 2|`Mobile` vs `Desktop` Conversion![Mobile vs. Desktop](images/mob_des.png)|
|Hypothesis 3|`Moscow + Moscow Oblast + Saint Peterburg` vs `Other cities` <img width="386" height="150" alt="image" src="https://github.com/user-attachments/assets/97d7e32d-6c01-4389-b65b-037814e7dd1f" />|

The purpose of hypothesis testing is to determine whether obesrved differences in Conversion Rates are statistically significant.

## Traffic Distribution
![Traffic Distribution](images/traffic.png)

## Efficency Traffic Source 
![Efficency Traffic Sources](images/efficency.png)

## Key Findings
|Reseach question|Result|Statistical significance|
|---------------|------|------|
|Organic vs. Paid|`Organic` = 0.858% `Paid` = 0.778%|*p_value* = 0.054970|
|Mobile vs. Desktop|`Mobile` = 0.879% `Desktop` = 0.942% |*p_value* = 0.000713|
|Geographical Perfomance|`Moscow + MO + SPB` = 0.926 `Other` = 0.892|*p_value* = 0.054970|

<img width="691" height="153" alt="image" src="https://github.com/user-attachments/assets/97cb01e2-d809-475c-abc2-0e997cc535ad" />

|Research question| Result|
|----|----|
|Best traffic sources| Highest Number of sessions - `ZpYIoDJMcFzVoPFsHGJL` (6215) / Highest CR - `iNFgfQPqHPBuvGCYtrQE` (2.43%)|
|Social media effectiveness| Highest CR = **12.3%** ; SMM channel / Traffic volume = **1.86M sessions**|

## Business Recommendations

1. Retain major traffic sources that drive the core volume of conversions, and further investigate the campaigns and cities that have already demonstrated high conversion rates.
2. Consider both model popularity and the share of sessions with a target action simultaneously. Additionally, investigate the user journey for models with high demand but relatively low conversion rates.
3. Recommeneded to investigate the `smm` segment and scale this specific direction.

## Limitations

* The analysis is based on recorded website interactioons.
* Target actions represent Conversion proxies and do not necessarily indicate completed subscriptions.
* Observed relationships do not necessarily imply causations.

## Requirements
* Python 3
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* IPython
* Jupyter Notebook

Install the required dependencies:
**pip install -r requirements.txt**

## Project Status

Capstone project in Data Analytics.

## Author

**Nikita Manukovskiy**


Data Analytics|Python|SQL|Business Intelligence|Statistics| 
