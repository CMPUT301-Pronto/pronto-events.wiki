# OO Analysis
## Event Lottery System - CRC Cards

## Class-Responsibility-Collaborator Analysis
This document contains the initial object-oriented analysis for the Event Lottery System.

Each card shows a class's responsibilities (what it knows and does) and collaborators (which other classes it works with), we could modify how we represent these later but this seemed straightforward way to get my thoughts together.

## ACTOR CLASSES
These represent the different types of users in the system.

## User (Abstract Base Class)
| CLASS: User (Abstract)  |
| ---------------  | --------------- |
| RESPONSIBILITIES   | COLLABORATORS |
| • Store device ID | • Profile | 
| • Store user role | • DeviceAuthenticator | 
| • Authenticate user | | 
| • Manage profile reference |  | 
| • Provide role identification |  | 

| Column 1 Header | Column 2 Header | Column 3 Header |
| --------------- | --------------- | --------------- |
| Row 1 Column 1 | Row 1 Column 2 | Row 1 Column 3 |
| Row 2 Column 1 | Row 2 Column 2 | Row 2 Column 3 |
| Row 3 Column 1 | Row 3 Column 2 | Row 3 Column 3 |
 






