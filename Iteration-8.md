In this iteration we will develop the functionality associated to UC9: _Statistics generation and analysis_

# Requirements and Analysis

For a better management of their business, the owners of Pilgrimfy can obtain some information and consult the statistics that corresponds to:
*  Number of businesses that have been added to Pilgrimfy
*  Number of pilgrims who have used and are using the application 
*  Number of pilgrims who are happy (see positive comments)
*  Analysis of the most important reviews from pilgrims about the businesses visited to improve some services

This part is important for the owners of Pilgrimfy in order to make possible changes in the future.

These aspects will be performed as wee can see in the following diagram:

![UC9- Statistics Generation](https://user-images.githubusercontent.com/115221547/207125255-15d39f1d-de3d-484c-8453-7a323f683c64.png)

# Design
Below diagram presents the overall design for UC9. The owners of the Pilgrimfy can obtain information about businesses, pilgrims and happy pilgrims (who gave rating 4 stars and higher) number. They also can generate analysis of the pilgrims' reviews (_generateAnalysis()_ method), which will print all crucial information and graphs, so that interpretation of the results will be as easy as possible. The _generateStatistics()_ method is meant for updating statistics.

![image](https://user-images.githubusercontent.com/115174681/207320981-2313535f-3445-4438-a53b-82a6d7ffef1b.png)

# Implementation

# Testing