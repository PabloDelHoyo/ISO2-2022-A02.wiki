In this iteration we will develop the functionality corresponds to UC7: _Creating the blog_

# Requirements and Analysis

During the trip, the pilgrims will have the option of creating a blog about the route they are following. 
In the blog they can publish photos and add comments about the points of interest of the route and their own experiences.

When the pilgrim makes a publication must indicate the route that he is taking. Any time the pilgrim can modify or delete 
information from the blog. The server has to process all the information.

The procedure to be carried out will be like we explain in this Static Class Diagram focus in the Analysis:

![Analysis model](https://user-images.githubusercontent.com/115221547/205637000-2cbf7474-3c48-48b6-ac62-ac3b26bb4a44.png)

# Design
Below diagram presents the overall design of the UC7. User can have up to one blog with multiple entries. Photos uploaded by the user are stored in the list of objects of the class Photo. It is possible to add or delete both entries and images.
![image](https://user-images.githubusercontent.com/115174681/205712836-a0108671-14ac-4fbe-bd09-17f9738778d7.png)

# Implementation
In this iteration we do the necessary implementation to crate a blog which include a class call blog which store all the information of a blog and implements the methods addPhoto and addEntry, we also create a class photo in which we store all necessary information of a photo.

# Testing
No errors found.