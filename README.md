## Olympics_Azure_Data_Engineering

🏅 Tokyo Olympic Data Analytics – End-to-End Azure Data Engineering Project
📘 Project Overview

This project demonstrates a complete Azure Data Engineering pipeline built for analyzing Tokyo Olympics data using real-world cloud services.
The goal was to design and implement an automated, scalable, and cloud-native solution for ingesting, transforming, storing, and visualizing Olympic datasets — turning raw data into actionable insights for analytics and reporting.

The architecture integrates Azure Data Factory, Data Lake, Databricks, Synapse Analytics, and Power BI to create a seamless data-to-dashboard flow.

🧱 Data Flow Architecture

<img width="1874" height="873" alt="Screenshot 2025-10-14 004214" src="https://github.com/user-attachments/assets/8b1d7bae-26d4-4351-8329-5a7f241d17c0" />

#🔹 Step 1 – Data Source

The project begins with structured Olympic datasets containing details on:

Athletes

Coaches

Medals

Teams

EntriesGender

Data sources were in CSV format hosted locally or on GitHub.

#🔹 Step 2 – Data Ingestion (Azure Data Factory)

Used Azure Data Factory (ADF) to orchestrate and automate data ingestion.

Created pipelines to extract data from source and load it into the Raw Zone (Bronze Layer) of Azure Data Lake Storage Gen2.

Implemented scheduled triggers for automated refresh.

Result: All raw CSVs are securely ingested and stored for further processing.

#🔹 Step 3 – Raw Data Store (Azure Data Lake Gen2)

Data Lake is structured into three layers:

Bronze → Raw, unprocessed data

Silver → Cleaned and standardized data

Gold → Aggregated, analytics-ready data

This setup ensures scalability, data versioning, and reusability for future analytics.

#🔹 Step 4 – Data Transformation (Azure Databricks)

Used Azure Databricks with PySpark for data transformation and cleaning.

# Performed:

- Schema alignment and null value handling

- Joining multiple datasets (Medals, Athletes, Teams, Coaches)

- Feature engineering (e.g., Total_Medals, Female_Participation_Rate)

# 🔹 Step 5 – Analytics (Azure Synapse Analytics)

- Loaded transformed data into Azure Synapse Analytics using external tables.

- Performed analytical queries and created summarized tables, such as:

SELECT 
    Country, 
    SUM(Gold) AS Gold_Medals, 
    SUM(Silver) AS Silver_Medals, 
    SUM(Bronze) AS Bronze_Medals, 
    COUNT(DISTINCT AthleteName) AS Athletes
FROM OlympicData
GROUP BY Country;

- Enabled Synapse SQL endpoint connection for Power BI integration.

# 🔹 Step 6 – Dashboard (Power BI / Looker Studio / Tableau)

- Connected Power BI directly to Azure Synapse to visualize:

🥇 Total Medals by Country

⚥ Gender Participation Trends

🏟 Discipline and Event Insights

🌍 Global Athlete Representation

- Optional integration available for Looker Studio or Tableau for cross-platform analytics.

  <img width="1307" height="728" alt="Screenshot 2025-10-14 005615" src="https://github.com/user-attachments/assets/202ba83d-00af-417f-b9b6-08f9ed938df2" />

<img width="1297" height="737" alt="Screenshot 2025-10-14 005627" src="https://github.com/user-attachments/assets/c4d256bd-1f78-4c58-b7e8-4f35304ab929" />


# 🧠 Key Features

✅ Automated, cloud-native ETL pipeline using Azure services
✅ Modular Data Lakehouse architecture (Bronze–Silver–Gold)
✅ Reusable and scalable data processing with Databricks + PySpark
✅ Analytical querying via Synapse SQL
✅ Business-ready dashboard in Power BI

| Category            | Tools & Services                   |
| ------------------- | ---------------------------------- |
| Data Ingestion      | Azure Data Factory                 |
| Data Storage        | Azure Data Lake Gen2               |
| Data Transformation | Azure Databricks (PySpark)         |
| Data Analytics      | Azure Synapse Analytics            |
| Data Visualization  | Power BI / Looker Studio / Tableau |
| Language            | Python, SQL                        |
| Cloud Platform      | Microsoft Azure                    |

# 📊 Key Insights

USA, China, and Japan lead the medal tally.

Female participation increased by over 40% compared to earlier editions.

Disciplines like Athletics, Swimming, and Gymnastics dominate in medal count.

European nations show higher athlete diversity per event.

# 🚀 End-to-End Workflow Summary

1️⃣ Data ingested via Azure Data Factory → stored in Data Lake (Bronze)
2️⃣ Cleaned & transformed in Databricks (Silver)
3️⃣ Aggregated for analytics in Synapse (Gold)
4️⃣ Visualized in Power BI → interactive Olympic Insights Dashboard

# 💡 Future Enhancements

Automate refresh using Azure Logic Apps or ADF triggers

Add real-time streaming data 

Integrate machine learning insights using Azure Machine Learning

# 📬 Connect with Me

💼 LinkedIn: https://www.linkedin.com/in/princy-soni-a1bb70283/
💻 GitHub: https://github.com/Soniprincy
📧 Email: soniprincy02@gmail.com

# 🏷️ Tags:

#AzureDataEngineering #DataFactory #Databricks #Synapse #PowerBI
#OlympicsData #DataAnalytics #ETL #CloudComputing #PortfolioProject
Aggregation of metrics by Country, Discipline, and Gender

Result: Transformed data written back to Data Lake Silver/Gold layer for downstream analytics.
