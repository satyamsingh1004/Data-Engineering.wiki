* Secure Data Ingestion
   * File encrypted using custom CMK is placed on SFTP
   * ADF retrieves and uncrypts the file using custom CMK
* Data Storage & Access
* Data Processing
* Monitoring & Compliance


* Azure Databricks
  Enable customer managed keys
* Azure Storage: All the data that is stored in azure storage is encrypted using MMK. CMK is to be used from AKV. The data however will be still encrypted using MMK, but in addition the MMK will be encrypted using the CMK.
* Azure Data Factory: Azure Data Factory encrypts data at rest, including entity definitions and any data cached while runs are in progress. By default, data is encrypted with a randomly generated Microsoft-managed key that is uniquely assigned to your data factory. For extra security guarantees, you can now enable Bring Your Own Key (BYOK) with customer-managed keys feature in Azure Data Factory. When you specify a customer-managed key, Data Factory uses both the factory system key and the CMK to encrypt customer data. Missing either would result in Deny of Access to data and factory.
Azure Key Vault is required to store customer-managed keys.
An Azure Key Vault admin grants permissions to encryption keys to the managed identity that's associated with the Data Factory
A Data Factory admin enables customer-managed key feature in the factory
Data Factory uses the managed identity that's associated with the factory to authenticate access to Azure Key Vault via Microsoft Entra ID
Data Factory wraps the factory encryption key with the customer key in Azure Key Vault
For read/write operations, Data Factory sends requests to Azure Key Vault to unwrap the account encryption key to perform encryption and decryption operations
There are two ways of adding Customer Managed Key encryption to data factories. One is during factory creation time in Azure portal, and the other is post factory creation, in Data Factory UI.
Reference: https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key
  

