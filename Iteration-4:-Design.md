# Iteration 4: Design

## 1. Introduction

### i. Purpose of the system

To provide the people of San Angelo with a simple method of accessing large amounts of COVID-19 data from the San Angelo area and the trends related to that data. It will also allow them to view specific data based on their demographic information.

### ii. Design goals

1. To create a user interface that is easily accessible and navigable to ensure the smoothest experience for users.

2. To format the subsystems and architecture of the system so that they interact as efficiently as possible with each other.

### iii. Definitions, acronyms, and abbreviations

_COVID-19:_ Coronavirus, previously known as 2019 novel coronavirus.

### iv. References

[City of San Angelo Website - COVID-19 Statistics](https://www.cosatx.us/departments-services/health-services/coronavirus-covid-19)

### v. Overview

## 2. Current Software Architecture



## 3. Proposed Software Architecture

### i. Overview
### ii. Subsystem decomposition

![](https://i.ibb.co/4NQ4Dwq/Untitled-Diagram-7.jpg)

### iii. Hardware/software mapping

![](https://i.ibb.co/fkCnnZ1/Untitled-Diagram-8.jpg)

### iv. Persistent data management

![](https://i.ibb.co/vHB38qx/Untitled-Diagram-11.jpg)

### v. Access control and security

![](https://i.ibb.co/SmSHyCM/Untitled-Diagram-10.jpg)

### vi. Global software control

The process begins with the user inputting some form of their personal data, either their age and gender or their email and what type of email they want to receive. This data is then sent to the server and the server processes what type of request it is. The server then takes action by either pulling the specified data from the database and sending it back to the user client to output to their screen, or by looking at the second email input and using it to determine whether the server sends a one-time email containing the graphical data or adding their email to the emailing list in the database.

### vii. Boundary conditions
## 4. Subsystem services

![](https://i.ibb.co/TKvJBjd/Untitled-Diagram-12.jpg)