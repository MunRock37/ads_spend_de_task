# Workflow: Cloud n8n + Snowflake  

I have used **Cloud n8n** as an orchestration tool and **Snowflake** as the data warehouse for this workflow.  

## Workflow Overview  

The workflow has a total of **5 nodes** in n8n:  

### 1. Manual Trigger Node  
- This is used to manually start the workflow.  

### 2. Google Drive Node  
- Since the free trial version of n8n does not allow reading CSV files directly, I used Google Drive to fetch the file.  
- For this, I set up **Google Drive API & services** to generate the **Client ID** and **Secret Key**.  
- These credentials were added inside n8n to connect Google Drive.  

### 3. CSV Extract Node  
- This node is used to extract data from the CSV file downloaded from Google Drive.  

### 4. Set Node  
- I used this node to add metadata before inserting the data into the warehouse.  

### 5. Snowflake Node  
- Before connecting, I created the following in Snowflake:  
  - **Database**: `marketing_data`  
  - **Schema**: `ADS`  
  - **Table**: `ads_spend`  
- A separate Snowflake credential was added inside n8n for the connection.  
- This node ingests the processed data into the Snowflake table.  

## Final Workflow  

1. Trigger workflow manually.  
2. Download CSV file from Google Drive.  
3. Extract the data from CSV.  
4. Add metadata.  
5. Insert the data into Snowflake (`marketing_data.ADS.ads_spend`).  
