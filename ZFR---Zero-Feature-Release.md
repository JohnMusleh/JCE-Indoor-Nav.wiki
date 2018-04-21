# Overview
This document summarizes the first iteration which is iteration zero, the first iteration is about planning, we create a kanban board and list all the tasks required to complete the project in the product backlog, we also begin to plan for the next iteration (iteration 1).  
All tasks are represented as an issue, when a task is done the issue is closed. (the board is automatically updated this way)

# Iteration Goals
our goal in this iteration is to provide a stable and good cornerstone for our development process, in order to do so we have focused our efforts on choosing and building a good development environment for our team members, we have chosen to use angular as our main programing language and after some consideration we have come to the conclusion it's the best to use the class's version control and other equipment, such as git, visual code, and firebase.
     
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
we will follow the class in dividing the project into iterations, which means four iteration that are in sync with the class submission, these four iterations will respectively focus on these subjects: navigation, offices description and search, multi-language support, and GUI. each iteration will involve some parts of the rest of the iteration -to insure compatibility- but will focus on it's current objective.
    

# Prototype
Our prototype is to build an indoor map with all destination locations listed in the map, in the SDS document we mentioned that we are trying to upload the floor plans to Google Indoor, we tried Google Indoor and turns out it will take at least 4 months to be done, and so we chose to switch to Indoor Atlas API but in the end it turns out that it's not compatible with angular, therefore we have finally decided to make our own navigation service, to create our own tiled map and to use Leaflet js which is a javascript library for mapping, we are currently in the process of creating a map for each floor.  
this is the navigation prototype, it is implemented using angular 2 
https://navigation-prototype1.firebaseapp.com


# Meeting Summaries
we have presented our project SRS to our costumer, we still didn't receive a response from them. 


# Process, Methods 
we will use Agile programming method with Kan-ban, which will be used to guide us through the process of finishing each iteration. 

# Tools
our programming language that we will use will be angular 2.
we will use Git-hub to share the code between our programmers, which will make it easier to submit iteration results.
we will use Git-hub services to implement Agile programming method, such as Git-hub Issues, Git-hub Project,...
 
 
# Next Iteration Planning
the next iteration will involve building a basic version of each element from the other iterations (navigation, offices descriptions, language support, and GUI) and starting on the navigation phase, which will involve a hopefully finished navigation interface with all it's elements implemented such as live GPS coordinations support, dynamic map, route planning and visual route directions. 

# links:
[SRS](https://github.com/alkerr/JCE-Indoor-Nav/wiki/SRS)
[SDS](https://github.com/alkerr/JCE-Indoor-Nav/wiki/SDS)
[User Manual](https://github.com/alkerr/JCE-Indoor-Nav/wiki/User-Manual)
[Product documentation](https://github.com/alkerr/JCE-Indoor-Nav/wiki/Product-documentation)
[Project Board](https://github.com/alkerr/JCE-Indoor-Nav/projects/1)
[Issues](https://github.com/alkerr/JCE-Indoor-Nav/issues)




