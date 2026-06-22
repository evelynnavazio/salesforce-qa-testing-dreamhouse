# SOQL Validation Queries

## Purpose

SOQL queries will be used to validate that data created or updated through the Salesforce UI is stored correctly in Salesforce.

## Sample Queries

```sql
SELECT Id, Name
FROM Property__c
LIMIT 10