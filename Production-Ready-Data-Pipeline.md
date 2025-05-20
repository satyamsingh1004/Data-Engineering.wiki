The production pipeline must have following features
* support for backfilling
* idempotent
* unit tests and data quality checks
* Monitoring, Logging and alerting


* A few common approaches to avoid duplicate data:
  * Deleting prior data by date
  * Using merge statements with a unique ID
  * Store data with the file name: Most common when using SFTP
  * Partition data by date and overwrite: One of the simplest and most common strategies
  * Deleting And Replacing The Old Table: This works when you don’t have a lot of data 