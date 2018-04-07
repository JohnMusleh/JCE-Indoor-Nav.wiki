# 1. Introduction
## 1.1 Goal
This project is for the Azrieli JCE Software Engineering course, The goal is to develop an application that gives new students and/or visitors the ability to easily navigate through the college campus and recognize the services provided by the college.
## 1.2 Scope
In this project 5 Software Engineering students develop a web application that allows users to navigate through the college campus.  
We address the problem that foreign students studying at Azrieli struggle to find the services they need for their college life, mainly because of the language barrier and also not being familiar with the college campus offices/services.  
## 1.3 Glossary
JCE: Jerusalem College of Engineering.  
Web Application: an application that runs on a website.  
Navigate to location: Be given a map and a route to follow in order to reach a specific location.  
GUI: Graphical User Interface.
## 1.4 Overview
Use Cases: This section holds the main use case diagram with all the use cases, the 2 main use cases are explained in details.    
User Stories: This section holds a table of all the user stories and a small description for each story.  
Requirements: This section holds the requirements of the application.  
GUI Prototype: This section holds a prototype of what the GUI screens looks like.  
&nbsp;
&nbsp;
# 2. Use Cases
## 2.1 Actor & Stakeholer Table
## 2.2 Main Use-case Diagram
![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/UseCaseDiagram1.svg)
### Navigate to destination:
| Navigate to destination| |
| ------------ |:-------------:|
| Main Actor:  | Visitor |
|  Purpose:   | Give visitor instructions to reach his destination.| 
| Stakeholders: |  Visitor and Google Maps Database| 
| Description: | The Visitor can navigate to his selected destination on the map. | 
|  Trigger: | Visitor picks location and selects Navigate   |
| Pre-conditions: | Visitor picked a location to navigate to, either from the menu or from the search |
| Post-conditions: | Route is shown on the map |
### UC2

|chose language||
| ------------ |:-------------:|
|Primary Actor:| visitior|
|Scope:| user's phone|
|Level:| user|
|Brief:| user chooses the language that he/she wants to use, while using the program|
|Stakeholders:| the user|
|Post conditions: |the language of the program is changed to the desired language|
|Success Guarantees:|the program restarts with the new language|
|Preconditions:| the user has downloaded the program|
|Triggers:| the user selects the desired language|
|Basic flow:| the user opens the program, chose an option to change the language, sees all the available languages, chooses the language that is desired, and confirms the Chosen language.   |
|alternate flow:| there is no alternative flow|

# 3.User Stories
|User story| Story| Details  |
| ------------- |:-------------:| -----:|
|  US1 | get directions  | as a visitor for the college i need find directions to my destination  |
| US2| get office list|     as a visitor i need to know what are the offices in the college|
|US3| get office information| as a visitor i need to to know what can be done in each office|
|US4| get college map| as a visitor i want to be able to see the map of the college|

# 4. Other / Non-functioanl Requirements
## Environmental Requirements
1. the user needs to be inside the college borders in order to use the program.
2. the user needs to open the program manually, link to program is found on college website.

## Hardware Requirements
1. a smartphone with web viewing abilities, active internet connection, and a working GPS system.
2. a sufficient storage space on the phone.

## Additional Requirements
1. access to Google Indoor API.
2. college's floor plan and permission to use it.
3. a link to the program needs to be added to the college's website.

## Programming Requirements 
1. a comfortable user's interface

# 5. User Interface Prototype