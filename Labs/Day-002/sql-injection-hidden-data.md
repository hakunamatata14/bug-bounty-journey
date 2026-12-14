# SQL Injection — Retrieval of Hidden Data

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability
SQL Injection (WHERE clause)

## Objective
Retrieve unreleased products by manipulating
the product category filter.

## Parameter
category

## Payload
' OR 1=1--

## Result
Successfully displayed unreleased products.

## Impact
An attacker could bypass application filtering
and retrieve data that should remain hidden.

## Learning
- SQL query structure
- SQL injection in WHERE clauses
- Boolean-based SQL conditions
- SQL comment syntax

## Status
Solved

