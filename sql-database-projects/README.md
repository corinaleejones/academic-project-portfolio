# Relational Database Design and SQL
**Golden Gate University — Managing SQL and NoSQL Data Structures**  
**August 22–December 19, 2026**

## Objective
Translate business rules into relational structures and use SQL to answer business questions.

## Coursework
- Designed relational schemas and ERDs with primary keys, foreign keys, and constraints.
- Created and populated MySQL tables.
- Developed views with multiple-table joins and used aggregation and grouping.
- Practiced data import/export and checked query results.

## Saved example: real estate schema
[Real_Estate.sql](Real_Estate.sql) preserves the saved course schema. It has six tables: State, City, ZipCode, HouseType, House, and Sale, using the re_ prefix.

A state contains cities; a city contains ZIP codes; a ZIP code contains houses. Each house has a house type and may have multiple sale records. Foreign keys connect those relationships.

## Review notes
This is a course artifact, not a production schema. The original script stores sale dates and prices as VARCHAR(30). A future revision should evaluate DATE and DECIMAL types and add representative validation cases. No fresh execution, performance benchmark, or production deployment is claimed here.

The file demonstrates schema definitions; it does not contain every join, view, or query completed during the semester.

## Skills
Relational modeling, SQL/MySQL, keys and constraints, joins, views, aggregation, import/export, data validation.
