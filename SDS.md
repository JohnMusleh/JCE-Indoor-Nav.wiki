# Introduction
This document defines the design of the JCE-Indoor-Nav project. It contains information 
about the structure of the various components in the project, as well as the interaction between them, various UML diagrams are used in this document in order to provide a full understanding of the system.  
This document also contains a risk management table in order to reduce or avoid risks that can affect the project during development.
The Risk Management is discussed under the section Risk Managment and it defines how risks are associated with the application. The risks will be identified, analyzed, and managed.
## Goals:
* Show and explain the internal architecture of the application.
* Assure that the application will meet the requirements listed in the SRS document.
* Assure that no problems would arise during development time.
* List all possible risks and the retaliation for each of them.


## Capabilities:
* Navigation: allow user to navigate to a specific destination through the college campus.


* Multi-Language: allow user to change application language at any time during usage, language will be stored locally for each user.
Risk: changing between left to right languages such as English to right to left language such as Hebrew and Arabic may cause unwanted behavior in the program, such as unaligned text and boxes.

* List and search destinations: display all available destinations and allow user to search for a specific destination either by name or by service provided.






# Design Perspective Using UML

## Class diagram

![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/sds/classdiag.png)

* Map class fetches tileset data of the building map from Google Maps API.  
* The Locator class fetches the data of all available destinations from JSON file sitting in the server and provide it to the Map and Menu class, it also translates geographical co-ordinates to tileset co-ordinates.
* The RoutingService gets the tileset data from the Map class and can provide the Map with a Route(list of way points) for the map to draw.  
* The LanguageService updates Menu and Map with the selected language.  
 

## Deployment Diagram:

![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/sds/deploymentdiag.png)

The three nodes (client device , web server and Google API servers) each communicate with eachother as shown in the diagram.  
The client uses the web browser component to fetch the application from the web server using HTTP.  
The application fetches the map tileset data from Google servers using Google API.  
The application has 4 components, the locator component fetches destinations data from JSON file, this makes it easy to change the destinations information in the future.(if an office changed its location/name/hours , simply update the JSON file)
 


## CRC Cards & Class/Object Diagrams:
![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/sds/CRC.png)

## Sequence Diagram:

in this sequence diagram we simplified the interactions between classes, this also helps in testability, but the navigation class, needs to contain the logic required to navigate the user to the destination, in case this turn out to be more complex than necessary the navigation class can be spread into more than one class to make it simpler
 
![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/sds/NavSequenceDiagram.png)
![Alt text](https://github.com/alkerr/JCE-Indoor-Nav/blob/master/data/sds/LangSequenceDiagram.png)


this diagram shows the user interaction in the program, and in this diagram we can see that the sections are independent of each other, which will help the user in choosing the appropriate action to use the program.

* in this diagram the user can go back to the main screen from most of the states. 


## Persistence and Data Storage:
1. the program will store user's language in the Internet browser's local storage.
2. the map of the college will be stored in the navigation API, in a JSON object in the main application.
3. the languages will be stored in a JSON object in the main application.
4. college offices' data, including name and description will be also stored in a JSON object.
5. college's points of interest (offices and facilities) will be stored in a separate JSON object.
6. way points and routes for the navigation service will also be stored in JSON object.


# Non-functional Requirements

1. intuitive design: the program need to be usable by college visitor, without needing a manual, while being able to access at least 60% of the program functionality at the first time of use.
2. speed: the program need to be usable by college visitor, without needing a manual, and in a time period less than 5 minutes for more than 70% of users.
3. ease of use: about 80% of people using the program need to be able to use it without feeling that it is difficult to use.
4. tidiness: the menus and screen elements needs to be relatively stable, and not keep jumping around while the user is using the program.

spreading the search,view,and navigation features -instead of combining them into one- helps in accomplishing those non functional requirements, as on one hand they give the user the ability to reach different parts the program more efficiently, and on the other hand gives the program more leverage in handling user's request.


# Risk Managment
This Risk Managment Table  discusses all the risks that could have an effect on the JCE-Indoor-Nav project.

| Risk | Severity | chance of happening | Response  | mitigation|
| ------------- |:-------------:| -----:|-----:|----:|
|  Lack of knowledge | HIGH | HIGH  | Research and study needed materials, request help when needed  |use simpler algorithms and features|
|  Difficulty knowing current floor  |  MEDIUM |HIGH| Manual floor selection option | always start from the floor that the user most likely to enter from|
| Users not using our product after installation | HIGH  |LOW  | Simple, intuitive, and fast GUI designed for the user |redesign the GUI to fit the user|
| Combining the project components not successful | HIGH |LOW| We shouldn't force the programmers to program to change their way of programming | adding adapter classes to link between different componenets|
| User take a lot of time using the program| MEDIUM|MEDIUM| Using the most simple and intuitive design possible| Changing the design of the GUI to fit the user|



# Product Documentation 

https://github.com/alkerr/JCE-Indoor-Nav/wiki/Product

# Testing 
 a prototype for our application has been made, which helped us in identifying the optimal way of testing the program.
 
 in the beginning we will focus the our testing to the navigation API - which is the heart of the program - in order to find the best method to integrate it.
 
 after testing the navigation API will we move to connecting it to our user's interface, and then to testing those elements together.
 at the same time we will begin testing the language conversion page, checking it's results.
 then we will move to connecting the college offices' data to the language page, in order to be able to change the language.
 at this point all that is left to test is the combination of all the elements that has been tested, which means testing the program in terms of compatibility between those elements.
 considering that the program should be usable at this point, now we can test user's interaction with the program, seeing their's reaction will help us in optimizing the product towards a user-friendly experience,   
 
 in case of failure in testing one of the components of our program, we will mainly try to do two things, the first being the simplification of the failed unit as to provide a partially working unit to work with, and the second being replacing the failed unit as to avoid the unnecessarily spending of resources, and to increase the efficiency of making the product helping in reaching a better product for the costumer. 

## Testing status

we are experimenting with using google indoor API for navigation, in case of failure and to ensure that we use the best tools for this job, we are also testing with different APIs and services, such as Indoor Atlas.

 
 
 