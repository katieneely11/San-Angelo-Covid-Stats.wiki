# Iteration 2 - Design
Team Runtime Error\
Team Members: Darian Espinoza and Kaitlyn Neely 

A software that gathers all of the San Angelo COVID-19 cases and sorts them according to age and gender.  A user can input their age and gender into the software and it will show the percentage of individuals in San Angelo that are also the same age and gender as the user.

## **Features list:**
* A user shall be able to enter their personal demographic information such as age and gender to compare it to the San Angelo statistics.
* A user shall be able to enter their email for either a one-time use of receiving the graphical data or to receive regular alerts about new cases.
* The system shall send out regular alerts based on a list of user-inputted emails when new data is received.
* The system shall retrieve data from the official City Of San Angelo website and add it to the existing data.
* The system shall output all current data in user-friendly graphical formats.

*If time permits:*
* A user shall be able to enter a specific start and end date and view data only from that time period.
* A user shall be able to combine the previously mentioned time period feature and be able to specify to only show data from a specific age/gender group from that time period.

## **UML Use Case Diagram:**  
[![28DGAG.md.png](https://iili.io/28DGAG.md.png)](https://freeimage.host/i/28DGAG)  


## **Key use-cases:**
### *Data Retrieval System*

**Function**

Retrieves and converts data into usable format.

**Description**

The raw data is retrieved from the [City Of San Angelo website](https://www.cosatx.us/departments-services/health-services/coronavirus-covid-19), then it is converted from the Excel spreadsheet format into the specific format used by the system through analysis of each element.

**Inputs**

Excel spreadsheet

**Source**

City Of San Angelo Website

**Outputs**

Data reformatted into system-friendly manner.

### *Email Retrieval and Alert System*

**Function**

Email alert/graphic-delivery system

**Description**

The user enters their email and specifies whether they want alerts about new cases or to receive a one-time email containing the current graphical data. After this, either the graphical data is immediately sent and the email is discarded, or the email gets added into the email list of the database and is sent updates when the system receives and processes new data.

**Inputs**

User email. Specification of what action they want to perform (sign up for alerts or receive graphics).

**Source**

Email input section of website

**Outputs**

Either the insertion of user email to email array list or none.

### *User Data Retrieval and Display*

**Function**

Specific user data retrieval.

**Description**

The user inputs their age and gender then the system pulls the references to each respective input and combines them to determine what age/gender group the user is part of. The system then uses that information to output the specific data associated with that age/gender group such as what percentage of the total data of the cases is from that age/gender group.

**Inputs**

User age and gender.

**Source**

User age and gender input section of website.

**Outputs**

References to data in database that match user-inputted age/gender.


## **UML Class Diagram:**  
[![28bsLl.md.png](https://iili.io/28bsLl.md.png)](https://freeimage.host/i/28bsLl)

## **Architecture:** 
* Major components of the website will be the total number of COVID cases in San Angelo that will be displayed as one of the first major elements, here there will be a graph that indicates how fast COVID numbers are going in San Angelo by the month. The website will get the information directly from San Angelo Live website and automatically update each day. This will be the only part of the website where users can not interact with any element.  
* Next there is the sign-up element that users can enter their email to receive updates of new COVID cases, as well as be emailed a copy of the graphics the website creates for them once they have entered all their demographic information. This is a basic input that lets users simply write their email into the textbox and then press enter. This will save their email address so the program can automatically update them with new cases and send them a copy of the graphics. 
* There will also be a place for users to input their age, race, and gender so they can see how many individuals that have similar demographics have had COVID. This will be a simple checkbox method for each of the three categories. Once they have entered their information graphs detailing those who have the same demographics that have gotten COVID in San Angelo will be shown. These graphs will take the information from the San Angelo Live website and then cross reference the information the user put into the program. 
* The JavaScript Library that will be used is React for front-end user interface. For the framework we will use Meteor. 

## **Code:**
The HTML/CSS layout has been made and the various sections have been labeled. The two input sections, user age/gender and user email, have been made, but they are not yet functional. Space has been set aside for the areas where the graphical data will be displayed, but nothing has been made for that yet either. 