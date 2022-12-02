In this iteration we will develop the functionality associated to UC5: _Route management_

# Requirements and Analysis
After a deep analysis of the requirements for this specific use case, we realized that route management is not the best name we could have given to the set of functionalities which are grouped in it. A better name would have been _Stage management_. This is because, as far as we know, a route is comprised of at least one stage.

With that aspect in mind, the pilgrim should be able to first create a route and then add the stages along with the date the pilgrim will start it and the time it might take. In addition, every route has a difficulty level. Finally, all of this can be done in a sort of calendar.

The above statements can be roughly summerized in the following diagram: \
![analysis_uc5](https://user-images.githubusercontent.com/115180726/204396515-fe53c741-09a7-4d49-b1e8-c134340cbf98.PNG)

# Design
Below diagram shows the general overview of the system and includes all requirements stated in the previous part. Domain package contains two classes: Route and Stage with attributes and methods necessary to meet specification.
![image](https://user-images.githubusercontent.com/115174681/204400545-72513d73-17f7-4a35-91d9-638bab118f09.png)

# Implementation
I create the new classes we need as it is show in the diagram so that the new functionality works and add it to the project.

# Testing 
1 error was found relatively to the introduction of a relative large range of negative values .
