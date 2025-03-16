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

## Data Model

### Screenshot
Below is a screenshot of the underlying star schema data model used in Power BI:
![Image](https://github.com/user-attachments/assets/2db95ec6-3f2d-48b9-b51f-dfc2b086e977)

### Tables & Key Fields

- **Fact Table**: `Orders`  
  - Order Date, Order Time, Product Quantity, Shipping Date, Store Code, User ID, etc.

- **Dimension Tables**:  
  - **Products**: Product Code, Category, EAN, Cost Price, Sale Price, etc.  
  - **Customers**: First Name, Last Name, Country, User UUID, etc.  
  - **Stores**: Country, Store Code, Country Region, etc.  
  - **Date**: Date, Month, Quarter, Year, custom columns for time intelligence.  


**Active Relationships (1-to-Many) from Dimensions to the Orders Fact:**
- **Date → Orders** on Date (1:*)  
- **Products → Orders** on Product Code (1:*)  
- **Stores → Orders** on Store Code (1:*)  
- **Customers → Orders** on User UUID / User ID (1:*)

