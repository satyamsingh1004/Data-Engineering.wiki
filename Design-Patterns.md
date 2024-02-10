# Source Replayability
* One can create a replayable source from a non-replayable source by dumping the incoming data into a raw/loading/base area.

# Idempotent
* Idempotency in data pipelines means that one can run a data pipeline multiple times with the same input, and the output will not change. Running a data pipeline numerous times with the same inputs will not create any duplicates or schema changes.
* For idempotency to work, we need replayable sources and an overwritable sink
* A common way to make your data pipeline idempotent is to use the delete-write pattern. Be very careful to only delete data that the data pipeline will re-create. Most libraries and frameworks offer an overwrite option (e.g. Spark overwrite) which is safer than deleting and writing.
* An idempotent pipeline will save you a lot of trouble when you have to rerun the data pipelines due to backfilling, failed runs, or other errors.

# Self-healing
The idea behind a self-healing pipeline is that the next pipeline run will “catch up” all the unprocessed data when an error occurs during a run.

# Testing
* Abstracting away data transformation code from data access code is key to ensuring unit tests can be written against data transformation logic. 
  Ensure data transformation code is testable

# Development
* Surface all parameters and user configuration files/environment variables to change pipeline behavior vs updating the code.

# write-audit-publish pattern
This one is critical for data quality. This pattern treats publishing to production as a contract. Write to a staging table, run your quality checks, if they pass, move the data from staging to production.

* It works in three stages:
  * writing data to a non-production environment,
  * auditing this data to identify and rectify quality issues
  * publishing data to production.


# Disconnected data pipelines
* Disconnected data pipelines depend on sinks of other data pipelines.

# Functional design
## Atomicity
A function should only do one task.

## No side effects
A function should not affect any external data (variable or other) besides its output.

## Factory pattern
* Use a factory pattern when multiple pipelines follow a similar pattern. 
* A factory will be responsible for creating the appropriate object

## Singleton pattern
* Use a singleton pattern when your program should only have one object of a class for the entirety of its run.
* The singleton pattern is commonly used in database connections, logs, etc. 
* 
In general, [Singleton is considered anti pattern](https://stackoverflow.com/questions/12755539/why-is-singleton-considered-an-anti-pattern)





# Other
* Are you pulling data from a production table? Make sure you are pulling from a replica database
* Python functions can accept inputs and produce outputs which are functions themselves (aka higher order functions). 
* Dataclasses are designed to store data as objects of the data class.
