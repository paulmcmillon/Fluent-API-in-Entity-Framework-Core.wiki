# Using Fluent API with Entity Framework Core
This repo contains example code using fluent API with entity framework core.  The initial commit demonstrates the required libraries and setup to begin using fluent API in a .NET Core project.  Some of the fluent API conventions you will find here include the following:

* Using primary keys and indexes
* Setting up composite keys
* Setting default values for columns
* Adding column constraints
* Adding foreign key relationships
* Handling cascade delete and update operations

## Upcoming Additions

Implementing global entity filters - using entity framework filters to eliminate filtering for _soft-deleted_ records filtering records based on a _tenant id_ for multi-tenant solutions.  Global filters are part of your DbContext configuration and negate the use of where clauses in you LINK expressions when querying your data.
 
Handling SQL Database connection issues and transient errors - how to properly handle intermittent connections issues and transaction failures for more resilient SQL database solutions in the cloud.

