# Overview
This document summarizes the first iteration which is iteration zero, The first iteration is about planning, We create a kanban board and list all the tasks required to complete the project in the product backlog, We also begin to plan for the next iteration (iteration 1).  
All tasks are represented as an issue, When a task is done the issue is closed. (The board is automatically updated this way).

# Iteration Goals
Our goal in this iteration is to provide a stable and good cornerstone for our development process. In order to do so, we have focused our efforts on choosing and building a good development environment for our team members. We have chosen to use angular as our main programing language and after some consideration we have come to the conclusion it's the best to use the class's version control and other equipment, such as git, visual code, and firebase.
     
# Product Backlog
| Task | Priority | Estimate |
| ------------ |:-------------:| :-----------------:|
|Create a tiled map for each floor | 1 | 1 |
|Collect destinations information for each floor | 2 | 1 |
| Write languageService component and connect it to map | 3 | 1 |
| Write locator component and connect it to map | 4 | 2 |
| Write routingService component and connect it to map | 5 | 2 |
| Write GUI and connect it with all the components | 6 | 2 |

# Total Estimation
We will follow the class in dividing the project into four iterations that are in sync with the class submission. These four iterations will respectively focus on the following subjects: navigation, office description and search, multi-language support, and GUI. Each iteration will involve some parts of the rest of the iteration -to insure compatibility- but will focus on it's current objective.
    

# Prototype
Our prototype is to build an indoor map with all destination locations listed in the map. In the SDS document, we mentioned that we are trying to upload the floor plans to Google Indoor, however, we tried Google Indoor and turns out it will take atleast 4 months to be done. Therefore, we have decided to create our own tiled map and to use Leaflet js which is a javascript library for mapping. We are currently in the process of creating a map for each floor.  
This is the navigation prototype, it is implemented using angular 2 
https://navigation-prototype1.firebaseapp.com


# Meeting Summaries
We have presented our project SRS to our costumer. We have not yet received any response from them. 


# Process, Methods 
We will use Agile programming method with Kan-ban, which will be used to guide us through the process of finishing each iteration. 

# Tools
The programming language that will be used is angular 2.
We will use Git-hub to share the code between our programmers, which will make it easier to submit iteration results.
We will use Git-hub services to implement Agile programming method, such as Git-hub Issues, Git-hub Project,...
 
 
# Next Iteration Planning
The next iteration will involve building a basic version of each element from the other iterations (navigation, offices descriptions, language support, and GUI) and starting on the navigation phase, which will involve a hopefully finished navigation interface with all it's elements implemented such as live GPS coordinations support, dynamic map, route planning and visual route directions. 

