# StayWell Student Accommodation: Database Project  

**Course:** DBA 110, Carteret Community College | **Spring 2026**  
**Grade:** 100%  
**Tools:** MySQL (tables and queries), Draw.io (ER diagram)  

## Overview
StayWell is a fictional company that manages rental properties for student housing and handles maintenance requests. I designed the database with an **entity-relationship (ER) diagram**, corrected errors in a provided MySQL schema script, built the tables, and wrote SQL queries against the data.

![StayWell ER diagram](staywell-er-diagram.jpg)

## Entities (tables)
| Entity | What it stores | Key |
|---|---|---|
| **Office** | StayWell's management offices | `Office_Num` |
| **Property** | Rental properties (size, rooms, floors, monthly rent) | `Property_ID` |
| **Owner** | Property owners and contact details | `Owner_Num` |
| **Resident** | Students living in a property | `Resident_ID` |
| **Service_Category** | Types of maintenance, such as plumbing and heating | `Category_Num` |
| **Service_Request** | A maintenance request for a property | `Service_ID` |

## Relationships
| Relationship | Meaning |
|---|---|
| Office to Property (one-to-many) | One office manages many properties |
| Owner to Property (one-to-many) | One owner can own many properties |
| Property to Resident (one-to-many) | One property can house many residents |
| Service_Category to Service_Request (one-to-many) | Each request falls under one category; a category has many requests |

## Building it in MySQL
| Step | What I did |
|---|---|
| Fixed the script | The provided schema script had errors; I found and corrected them |
| Built the tables | Created the tables with primary keys and data types, then loaded the data |
| Wrote queries | Used SQL queries to retrieve and analyze the data |

## What I learned
- How to turn a business scenario into entities, attributes, and relationships
- How primary and foreign keys link tables together
- How to find and fix errors in a database script

## Skills demonstrated
Relational database design • ER diagrams • Primary and foreign keys • Data modeling • MySQL • SQL queries

*The database scenario was provided by my course. The ER diagram is my own work.*
