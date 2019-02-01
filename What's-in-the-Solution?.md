# What's in the Solution?
## Solution Items
### DataFactoryPipeline Folder
This folder contains the JSON and PowerShell needed to create the Data Factory Pipeline.
* AzureKeyvaultLinkedService.json  
   - JSON Definition of the Linked Service in Data Factory that enables it to connect to and read the Azure Key Vault
* DataFactoryScanner.ps1  
   - PowerShell Script to create the Azure Data Factory objects. (Installs the Az (Azure) module.)
* LinkedService.json  
   - JSON Definition of the Azure SQL connection to the database.
* SourceDataset.json  
   - JSON Definition of the Data Factory Dataset for SourceTable in the database.
* SourceToTargetPipeline.json  
   - JSON Definition of the Data Factory Pipeline that defines the Copy activity from the Source Dataset to the Target Dataset.
* TargetDataset.json  
   - JSON Definition of the Data Factory Dataset for TargetTable in the database.
### README.md File
The Read Me file for this GitHub repository.
## DataFactoryScan Project
This project is the WebJob that will run in Azure to compare the Data Factory Pipeline with the Database Tables.
* App.Config  
* DFSDataFactoryClient.cs 
   - This class connects to and interacts with the Azure Data Factory. 
* DFSKeyVaultClient.cs  
   - This class connects to and interacts with the Azure Key Vault.
* Program.cs  
   - The main entry point of the WebJob application.
* Scanner.cs  
   - The Data Factory scanner logic that finds the Copy Activities and then loads the Dataset Definition and the Table Definition for comparison.
* SchemaComparer.cs  
   - The class that actually compares the Dataset Structure and the Table Schema, translating DataTypes back and forth.
* SchemaTableColumn.cs  
   - An Enumeration of the DataTable Columns in the "Columns" Schema pulled from the SQL Connection by this line of code:
    ```csharp
    DataTable tableSchema = conn.GetSchema("Columns", tableRestrictions);
    ```
## DataFactoryScanDB Project
This project contains the Database creation scripts to create the SQL Azure Database that the Data Factory Pipeline refers to.
* DataFactoryScanSample (Schema) Folder
   - Tables Folder
      - TableSource.sql  
         - Definition of the source table for the Copy Activity.
      - TableTarget.sql  
         - Definition of the target table for the Copy Activity.  
* Security Folder
   - DataFactoryScanSample.sql   
      - Definition of the schema for TableSource and TableTarget.  
   - ETLUser.sql    
      - Definition of the ETLUser account that Data Factory will use to access the database.  
   - RoleMembership.sql  
      - The SQL statement that assigns the ETLUser to the db_owner role.  **This is very insecure.**  ETLUser should have much more specific rights in your environment.  