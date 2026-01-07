# End-to-End Insurance Analytics (AWS + Snowflake + Power BI)

## 📊 Dashboard Preview
<img width="1315" height="738" alt="Screenshot 2026-01-07 165852" src="https://github.com/user-attachments/assets/02a945b4-e0a6-4c0e-9362-8babfda27280" />
<img width="1316" height="742" alt="Screenshot 2026-01-07 165902" src="https://github.com/user-attachments/assets/8eb14150-f966-4bf2-9d7f-73f89fd6391a" />
<img width="1314" height="739" alt="Screenshot 2026-01-07 165911" src="https://github.com/user-attachments/assets/ebfc35a1-37f4-4cad-a085-dde9bff38305" />
<img width="1315" height="740" alt="Screenshot 2026-01-07 165920" src="https://github.com/user-attachments/assets/4e69e16e-8a38-42d7-8b7f-4105ce7a5683" />





---

## 🏗️ Architecture & Workflow
This project demonstrates a professional data pipeline moving from raw storage to cloud warehousing and final visualization:

1.  **Data Storage (AWS S3)**: Raw insurance CSV data was hosted on AWS S3 buckets.
2.  **Data Warehousing (Snowflake)**: Created an external stage to ingest data from S3 into Snowflake.
3.  **Transformation (SQL/Snowflake)**: Performed heavy lifting (Data Cleaning, Deduplication, and Categorization) directly in Snowflake using SQL.
4.  **Visualization (Power BI)**: Connected Power BI to Snowflake via DirectQuery/Import to build the final executive dashboard.



---

## 🔍 Key Insights & Impact
* **Financial Scale**: Analyzed **$5.88M in total Premiums** and **$16.91M in Claims** across Travel, Health, Auto, Life, and Home segments.
* **Operational Trends**: Identified that the **Adult** age group carries the highest claim volume ($8.6M), suggesting a need for targeted risk assessment in this bracket.
* **Sentiment Analysis**: Processed customer feedback to find that while "Renewal" is a strength, "Phone Support wait times" is a critical pain point affecting customer retention.

---

## 🛠️ Technical Skills Demonstrated
* **Cloud Infrastructure**: Configuring AWS S3 buckets and IAM roles for secure data access.
* **Snowflake Engineering**: 
    * Creating Databases, Schemas, and Warehouses.
    * Writing SQL for data transformation (handling the "messy" feedback data).
    * Managing Stages and File Formats for automated data loading.
* **Power BI Development**: 
    * Connecting to Snowflake cloud.
    * Advanced DAX for financial KPIs.
    * UI/UX design for executive-level reporting.
* **Version Control**: Managed project files using the **Power BI Project (.pbip)** format for professional Git integration.

