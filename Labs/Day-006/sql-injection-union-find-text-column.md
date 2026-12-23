# Day 006 - SQL Injection UNION Attack: Finding a Column Containing Text

## Platform
PortSwigger Web Security Academy

## Lab Difficulty
Practitioner

## Vulnerability
SQL Injection - UNION-based SQL Injection

## Objective
Retrieve the string `yMeJhq` from the database using a UNION-based SQL injection attack.

## Testing Process

1. Opened the Gifts product category page.
2. Identified the `category` parameter as the injection point.
3. Confirmed that the original query worked.
4. Identified that the query returned three columns.
5. Tested the columns to identify which one accepted text.
6. Successfully retrieved the required string.

## Successful Payload

```sql
' UNION SELECT NULL,'yMeJhq',NULL--
