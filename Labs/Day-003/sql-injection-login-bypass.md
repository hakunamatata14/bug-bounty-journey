# SQL Injection — Login Bypass

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
SQL Injection in Login Function

## Objective
Authenticate as administrator without knowing
the administrator password.

## Injection Point
Username parameter

## Payload
administrator'--

## Result
Successfully authenticated as administrator.

## Impact
Authentication bypass and potential unauthorized
administrative account access.

## Root Cause
Unsafe SQL query construction and improper
input handling.

## Prevention
- Use parameterized SQL queries.
- Avoid dynamic SQL concatenation.
- Apply secure authentication practices.

## Status
Solved
