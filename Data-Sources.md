## Data Sources
All data sources underwent an ETL (Extract, Transform, Load) process in the Power Query Editor, ensuring data consistency, resolving missing or invalid records, and enforcing proper relationships for the star schema. This comprehensive approach enables efficient analytics and clear, meaningful visualisations within Power BI.

1. **Azure SQL Database**  
   - Holds the `Orders` table, which initially contained raw data from various sources.  
   - After performing cleaning and transformations in the Power Query Editor (removing duplicates, handling null values, etc.), the `Orders` table has **120,000 rows**.

2. **CSV File**  
   - Contains product information used to populate the `Products` table.  
   - Post-cleaning in the Query Editor, the `Products` table has **1,829 rows**.

3. **Azure Storage**  
   - Stores the `Stores` table in CSV form.  
   - After ETL (transformations, data-type corrections, and quality checks), the `Stores` table has **440 rows**.

4. **Zip Folder of 3 CSV Files**  
   - Each file corresponds to a specific region, collectively forming the `Customers` table.  
   - Following data cleaning and standardisation in Power Query, the `Customers` table has **15,278 rows**.

5. **Custom Date Table & Measures Table**  
   - A **Date** table was created within Power BI to support time intelligence features (e.g., year-over-year comparisons, quarterly aggregations).  
   - A **Measures** table was also constructed for storing DAX calculations and KPIs.
