# Google Ads Sales Analysis

This project analyzes a Google Ads sales dataset to extract actionable insights for SEO specialists and marketing stakeholders. The analysis involves data cleaning, SQL querying, and visualization to inform strategic decisions.

## Project Overview

The goal of this analysis is to identify key performance drivers within the Google Ads data. By examining metrics such as clicks, impressions, conversions, and cost, we can determine which campaigns, keywords, and demographics are performing best and provide data-driven recommendations for optimization.

## About the Dataset

The dataset used in this project is `GoogleAds_DataAnalytics_Sales_Uncleaned.csv`, which is an uncleaned export of Google Ads campaign data. It contains the following columns:

-   **Ad_ID:** A unique identifier for each ad.
-   **Campaign_Name:** The name of the advertising campaign.
-   **Clicks:** The number of clicks the ad received.
-   **Impressions:** The number of times the ad was shown.
-   **Cost:** The total cost of the ad campaign.
-   **Leads:** The number of leads generated.
-   **Conversions:** The number of conversions (desired actions taken by the user).
-   **Conversion Rate:** The percentage of clicks that resulted in a conversion.
-   **Sale_Amount:** The total sale amount generated from the conversions.
-   **Ad_Date:** The date the ad was run.
-   **Location:** The geographical location where the ad was shown.
-   **Device:** The type of device (e.g., desktop, mobile) on which the ad was displayed.
-   **Keyword:** The keyword that triggered the ad.

## Technologies Used

-   **Python:** The core language used for data manipulation and analysis.
-   **Pandas:** For data cleaning, transformation, and creating DataFrames.
-   **NumPy:** For numerical operations and handling missing data.
-   **SQLite:** An in-memory SQL database used for querying the dataset.
-   **Matplotlib & Seaborn:** For creating static visualizations to understand data distributions and relationships.

## Data Cleaning and Preparation

The initial dataset contained several inconsistencies and missing values that were addressed before analysis:

-   **Missing Values:** Numerical columns with missing data (`Clicks`, `Impressions`, `Cost`, `Leads`, `Conversions`, `Conversion Rate`, `Sale_Amount`) were filled using the median value to maintain data integrity without skewing the distribution.
-   **Data Formatting:** `Cost` and `Sale_Amount` columns were converted from string format (with '$') to numeric types. `Ad_Date` was standardized to a consistent datetime format. `Location` and `Device` values were converted to lowercase to ensure uniformity.

## SQL Queries and Insights

Several SQL queries were executed to extract insights relevant to SEO and campaign performance.

### 1. Top Performing Keywords by Clicks and Impressions

-   **Query:**
    ```sql
    SELECT 
        Keyword, 
        SUM(Clicks) AS TotalClicks, 
        SUM(Impressions) AS TotalImpressions
    FROM ads_data
    GROUP BY Keyword
    ORDER BY TotalClicks DESC, TotalImpressions DESC
    LIMIT 10;
    ```
-   **Insight:** Keywords like "online data analytic," "data analytics course," and "learn data analytics" are the primary drivers of both clicks and impressions. SEO efforts should be concentrated on creating and optimizing content around these high-traffic keywords.

### 2. Top Performing Campaigns by Conversions and Sales

-   **Query:**
    ```sql
    SELECT 
        Campaign_Name, 
        SUM(Conversions) AS TotalConversions, 
        SUM(Sale_Amount) AS TotalSaleAmount
    FROM ads_data
    GROUP BY Campaign_Name
    ORDER BY TotalConversions DESC, TotalSaleAmount DESC
    LIMIT 10;
    ```
-   **Insight:** Campaigns such as "DataAnalyticsCourse" and "Data Anlytics Corse" are the most effective in generating both conversions and revenue. A larger portion of the marketing budget should be allocated to these high-performing campaigns to maximize return on investment.

### 3. Performance by Location

-   **Query:**
    ```sql
    SELECT 
        Location, 
        SUM(Clicks) AS TotalClicks, 
        SUM(Impressions) AS TotalImpressions, 
        SUM(Conversions) AS TotalConversions
    FROM ads_data
    GROUP BY Location
    ORDER BY TotalConversions DESC, TotalClicks DESC
    LIMIT 10;
    ```
-   **Insight:** The "hyderabad" location shows significantly higher engagement and conversion rates, indicating a strong market presence and suggesting potential for targeted, localized campaigns.

### 4. Performance by Device

-   **Query:**
    ```sql
    SELECT 
        Device, 
        SUM(Clicks) AS TotalClicks, 
        SUM(Impressions) AS TotalImpressions, 
        SUM(Conversions) AS TotalConversions
    FROM ads_data
    GROUP BY Device
    ORDER BY TotalConversions DESC, TotalClicks DESC;
    ```
-   **Insight:** Desktop and mobile devices are the top contributors to conversions and sales. It is crucial to optimize ad creatives, landing pages, and the overall user experience for both to improve conversion rates.

### 5. Cost Per Conversion by Campaign

-   **Query:**
    ```sql
    SELECT 
        Campaign_Name, 
        SUM(Cost) / SUM(Conversions) AS CostPerConversion
    FROM ads_data
    WHERE Conversions > 0
    GROUP BY Campaign_Name
    ORDER BY CostPerConversion ASC
    LIMIT 10;
    ```
-   **Insight:** This query helps identify the most cost-effective campaigns. Campaigns with a lower cost per conversion are more efficient at turning ad spend into valuable customer actions.

## Conclusion

The analysis underscores the importance of a data-driven approach to optimizing Google Ads campaigns. By focusing on the highest-performing keywords, campaigns, and locations, and by tailoring strategies for different devices, the marketing team can enhance both the effectiveness and efficiency of their advertising spend.
