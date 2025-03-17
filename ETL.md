### Data Cleansing
* correcting misspellings
* resolving domain conflicts: addressing inconsistencies in how data is represented across different source systems. They occur when the same piece of 
  information is represented differently across various data sources.
  Imagine you're merging customer data from two different systems:
  System A: Stores customer "State" as "CA," "NY," "TX."
  System B: Stores customer "State" as "California," "New York," "Texas."
  This is a domain conflict. You need to resolve it to have consistent data in your target system.
* dealing with missing elements
* parsing into standard formats

### Presentation Area
* dimensional modeling is the most viable technique for delivering data to DW/BI users.
* it must contain detailed, atomic data. the presentation area also may contain performance-enhancing aggregated data. it is completely unacceptable to 
  store only summary data in dimensional models while the atomic data is locked up in normalized models.